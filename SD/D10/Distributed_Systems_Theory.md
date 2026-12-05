# System Design Study Notes

**Day 10: Distributed Systems Theory**

## Syllabus for Day 10: Distributed Systems Theory

Days 8 and 9 kept saying "messages can be lost," "consumers can crash," and "duplicates happen." Today explains **why**. This is the theory underneath everything else in Week 2: why a group of machines can't simply agree on what time it is, who's in charge, or whether another machine is still alive, and the tools engineers use to cope.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Why distributed systems are hard: partial failure, unreliable networks, no shared clock
- Time and ordering: physical vs logical clocks, Lamport clocks, vector clocks (concept level)
- Consensus in plain English: what Raft does (leader election, log replication)
- Leader election and split brain
- Quorum reads and writes (R + W > N)
- Gossip protocols and failure detection
- Fencing tokens and why distributed locks are tricky

### Practice

- Walk through a 5-node cluster where the leader dies. What happens next?
- Given N=3, choose R and W for a read-heavy system, then for a write-heavy one.

### You're done when

You can explain why two nodes might both think they're the leader, and how to prevent damage.

## Concept 1: Why Distributed Systems Are Hard

### The idea in one line

On one machine, things either work or crash. Across many machines, **parts fail independently**, **messages get lost or delayed**, and **every machine has its own clock**, so you often **can't tell whether another machine is slow, dead, or just unreachable**.

### Simple example: planning dinner by text message

You text a friend: "Dinner at 8?" An hour passes with no reply. What happened?

- Your message **never arrived** (bad signal).
- They **read it and are thinking**.
- Their **phone died**.
- They **replied "Yes!"**, but **their reply was lost**.
- They replied, and it's **still on its way**, delayed by a weak network.

From your side, **all five look exactly the same**: silence. You have to decide what to do **without knowing which one is true**. Book the table anyway? Text again (and maybe confuse them with two messages)? Give up?

That is a distributed system. Your phones are **nodes**, the texts are **network messages**, and the silence is a **timeout**. Every design pattern you've learned this week (retries, idempotency, outbox, at-least-once delivery) exists because of this one problem.

### One machine vs many machines

|   | One machine | Many machines (distributed) |
|---|---|---|
| Failure | **Total**: the whole thing works, or the whole thing crashes | **Partial**: some parts work while others fail |
| Calling a function | Always returns (or throws) | A network call may **never return**, or return **after you gave up** |
| Knowing what happened | The result is right there | You may **not know** if the other side did the work |
| Time | One clock, always moves forward | **Many clocks**, slightly different, and they can **jump** |
| Shared memory | Yes: everyone sees the same variable | **No**: each node has its own copy, and copies can **disagree** |
| Debugging | Reproducible, mostly | Depends on **timing**. Bugs can appear once a month |

The key word is **partial**. A program on one machine is built to assume everything else is running. A distributed program has to assume **anything else might not be**, at any moment.

### Problem 1: partial failure

#### The problem

The Order service calls the Payment service to charge a card. It waits 2 seconds, and gets **nothing**. There are five possibilities:

```
Order service ───── "charge ₹2,499" ─────→ Payment service

Case A:  request lost on the way              → card NOT charged
Case B:  Payment crashed before charging      → card NOT charged
Case C:  Payment charged, then crashed        → card CHARGED
Case D:  Payment charged, the reply was lost  → card CHARGED
Case E:  Payment is just slow (GC, overload)  → card WILL BE charged, later
```

| Case | Was the card charged? | Safe to retry? |
|---|---|---|
| **A. Request lost** | No | Yes |
| **B. Crashed before the work** | No | Yes |
| **C. Crashed after the work** | **Yes** | **No: double charge** |
| **D. Reply lost** | **Yes** | **No: double charge** |
| **E. Just slow** | **Not yet, but soon** | **No: double charge** |

The Order service **sees the same thing in all five cases**: a timeout. It **cannot know** which one happened.

#### What this forces you to do

- Make the operation **idempotent** (Day 2's idempotency keys): retrying with the same key can't charge twice.
- Have a way to **ask afterwards**: "What happened to payment `idem-77`?"
- **Reconcile** later (Day 24): compare your records with the payment provider's.

This is why "exactly-once" is so hard (Day 8 and Day 11). It's not that engineers haven't tried. It's that **the caller can't tell cases A and D apart**.

### Problem 2: the network is unreliable

Inside a data centre, networks are fast and usually fine. But "usually" isn't "always." A message between two nodes can be:

| What can happen | Example cause |
|---|---|
| **Lost** | A switch drops packets under load, or a cable or NIC is faulty |
| **Delayed** (by milliseconds, or by seconds) | A congested link, a retransmission, a busy receiver |
| **Duplicated** | A retry at some layer sends it twice |
| **Reordered** | Two messages take different paths and arrive in the opposite order |
| **Cut off completely** (a **network partition**) | A switch fails, a misconfigured firewall rule, a cloud zone loses connectivity |

#### Network partitions

A **partition** splits the cluster into groups that **can't talk to each other**, even though **every node is still running**:

```
Before:            [A] ── [B] ── [C] ── [D] ── [E]      all connected

Partition:         [A] ── [B]   ╳╳╳   [C] ── [D] ── [E]
                    group 1            group 2
                   "C, D, E are dead"  "A, B are dead"
```

Both sides think the **other** side has died. **Neither is right.** If both sides keep accepting writes as if they were the only survivors, the data **splits into two versions**. This is **split brain**, and Concept 4 is all about preventing it.

Partitions aren't rare theory. Large cloud providers and companies publish post-incident reports involving them regularly, and Day 4's CAP theorem is really a statement about what you must give up **when a partition happens**.

### Problem 3: timeouts are the only tool, and they're a guess

Since you can't see inside another machine, the only way to detect a problem is: **"if I hear nothing for X seconds, assume something is wrong."**

The trouble is choosing X:

| Timeout | Good | Bad |
|---|---|---|
| **Short** (e.g. 200 ms) | Notices real failures **fast** | Declares **slow but healthy** nodes dead. Causes needless failovers, retries, and duplicate work |
| **Long** (e.g. 30 s) | Rarely wrong | Users wait a long time before you react to a **real** failure |

Worse, declaring a node dead **adds load**: its work moves to other nodes, which can make **them** slow, which makes **them** look dead too. That's how one slow node can turn into a **cascading failure** (Day 13 covers circuit breakers and load shedding).

**What good systems do:**

- Base timeouts on **measured** latency (for example, a little above p99.9), not guesses.
- Use **adaptive failure detectors** that learn normal response times (Concept 6, phi accrual).
- **Retry with backoff and jitter** (Day 13), and make the retried operation **idempotent**.

### Problem 4: there is no shared clock

Every machine has its own **quartz clock**, and no two run at exactly the same speed.

| Clock problem | What it means |
|---|---|
| **Drift** | Clocks run slightly fast or slow. Without correction, two machines can drift apart by **seconds per day** |
| **NTP is approximate** | Network Time Protocol syncs clocks over the network, typically to within **a few milliseconds** in a data centre, and much worse across the internet or under load |
| **Clocks jump** | When NTP corrects a clock, it can jump **forwards or backwards**. A timestamp taken later can be **earlier** than one taken before it |
| **Leap seconds and misconfiguration** | Have caused real outages. A misconfigured NTP server can push a whole fleet's time off |
| **Virtual machine pauses** | A VM can be paused (live migration, a noisy neighbour), and its clock jumps when it resumes |

#### Why this matters: "last write wins" can lose data

Many systems resolve conflicts with **last write wins (LWW)**: keep the write with the **latest timestamp**. With skewed clocks, that goes wrong:

```
Node A's clock is 100 ms AHEAD.   Node B's clock is correct.

Real time 10:00:00.000   User 1 writes price = 500 via Node A  → stamped 10:00:00.100
Real time 10:00:00.050   User 2 writes price = 450 via Node B  → stamped 10:00:00.050

LWW keeps the "latest" timestamp → price = 500
But User 2's write REALLY happened later. It's silently thrown away.
```

No error, no log. The newer write just disappears. This is why Cassandra-style LWW needs care, and why systems that need correct ordering use **logical clocks** (Concept 2) or **consensus** (Concept 3) instead of wall-clock time.

#### Two kinds of clock in your code

| Clock | Java | Use it for | Don't use it for |
|---|---|---|---|
| **Time-of-day (wall clock)** | `System.currentTimeMillis()`, `Instant.now()` | Showing dates to users, log timestamps | **Measuring durations** or **ordering events across machines**. It can jump |
| **Monotonic** | `System.nanoTime()` | **Measuring how long something took** on one machine. It never goes backwards | Comparing between machines. The number means nothing outside its own process |

```
// Wrong: a clock correction mid-call can make this negative or huge
long start = System.currentTimeMillis();
callPaymentService();
long took = System.currentTimeMillis() - start;

// Right: monotonic, safe for durations
long start = System.nanoTime();
callPaymentService();
long tookMs = (System.nanoTime() - start) / 1_000_000;
```

### Problem 5: a process can pause at any moment

Even on a healthy machine, your code can **stop running** for a while without knowing it:

| Pause | Typical length |
|---|---|
| **Stop-the-world garbage collection** (Day 19) | Milliseconds, occasionally **seconds** with a big heap and a poorly tuned collector |
| **VM paused or live-migrated** | Up to seconds |
| **Swapping to disk** under memory pressure | Seconds |
| **Container CPU throttling** (Kubernetes limits) | Tens to hundreds of milliseconds, repeatedly |

From the inside, the thread **doesn't notice**: it runs one line, then the next, and seconds have passed in between. This creates one of the most dangerous bugs in distributed systems:

```
// A node holds a 10-second lease ("I'm the leader" / "I hold the lock")
if (lease.isValid()) {            // checked at 10:00:00.000 → valid until 10:00:10
    // ──── 15-second GC pause here ────
    // Meanwhile the lease expired, and ANOTHER node became leader
    storage.write(data);          // runs at 10:00:15 → we still think we're the leader!
}
```

Two nodes now both believe they're in charge, and **both write**. Checking "am I still the leader?" doesn't help, because the pause can happen **right after** the check. The fix is **fencing tokens** (Concept 7): the **storage** rejects writes from an old leader, instead of trusting the leader to know it's old.

### The eight fallacies of distributed computing

Engineers at Sun Microsystems listed eight assumptions that newcomers wrongly make. They're worth knowing by name:

| Fallacy | Reality |
|---|---|
| 1. **The network is reliable** | Messages are lost, delayed, duplicated, and partitioned |
| 2. **Latency is zero** | Every call costs time, and across regions it costs a lot (Day 1) |
| 3. **Bandwidth is infinite** | Large payloads and chatty protocols saturate links |
| 4. **The network is secure** | Traffic can be read or tampered with (Day 18: mTLS) |
| 5. **Topology doesn't change** | Nodes come and go, IPs change, and autoscaling moves things constantly |
| 6. **There is one administrator** | Many teams, many configs, and cloud providers you don't control |
| 7. **Transport cost is zero** | Serialisation, network transfer, and cross-zone traffic all cost CPU and money |
| 8. **The network is homogeneous** | Different hardware, versions, clouds, and protocols are mixed together |

### What kinds of failure do we plan for?

| Failure model | Meaning | Do we design for it? |
|---|---|---|
| **Crash-stop** | A node stops and never comes back | Yes, but it's too simple on its own |
| **Crash-recovery** | A node stops, then **restarts**, possibly having **lost memory** but keeping its disk | **Yes: the usual assumption** in system design |
| **Byzantine** | A node **lies** or behaves arbitrarily (bugs, hacking) | Usually **no**, except blockchains and some aerospace and safety systems. Far more expensive |

And for timing, real systems are **partially synchronous**: most of the time messages and processing are reasonably fast, but **sometimes** delays are unbounded. Good algorithms (like Raft) are **always safe** (never give a wrong answer) and **usually live** (they make progress when the network behaves).

### What this means for design

Everything in Week 2 is a response to these problems:

| Problem | Design response | Where you learn it |
|---|---|---|
| Can't tell if a call worked | **Idempotency keys**, dedupe, reconciliation | Day 2, Day 8, Day 11 |
| Messages lost or duplicated | **At-least-once delivery + idempotent consumers**, outbox | Days 8 and 9 |
| Clocks disagree | **Logical clocks**, version numbers | Concept 2 |
| Nodes must agree on one answer | **Consensus** (Raft) | Concept 3 |
| Partitions create two leaders | **Majority quorums**, leader terms | Concepts 4 and 5 |
| Knowing who is alive | **Heartbeats, gossip, adaptive failure detectors** | Concept 6 |
| Paused nodes act on stale beliefs | **Fencing tokens** | Concept 7 |
| Slow nodes drag others down | **Timeouts, backoff with jitter, circuit breakers, load shedding** | Day 13 |

### Before/after: how an answer sounds

**Before**

> "If the payment service doesn't respond, we'll retry."

The interviewer will ask, "What if the first call actually succeeded?"

**After**

> "A timeout doesn't tell us whether the payment happened: the request may have been lost, or the charge may have succeeded and only the reply was lost. So every charge carries an idempotency key, retries reuse the same key, and the payment service returns the original result for a repeated key. Timeouts are based on measured p99.9 latency, retries use exponential backoff with jitter, and a nightly reconciliation with the provider catches anything that slips through. I'd also avoid using wall-clock timestamps to order these events across services, because clocks can be skewed by milliseconds or jump. We'd use version numbers instead."

### Remember this

- **Partial failure** is the defining problem: some parts work while others don't.
- A **timeout** can mean lost request, crash before, crash after, lost reply, or just slow. **You can't tell which.**
- Networks **lose, delay, duplicate, and reorder** messages, and **partitions** split the cluster into groups that each think the other is dead.
- Timeouts are a **guess**: too short causes false alarms and cascades, too long makes recovery slow.
- **Clocks drift and jump.** Don't use wall-clock time to order events across machines. Use `nanoTime()` for durations.
- **Last write wins** with skewed clocks **silently loses data**.
- A process can **pause for seconds** without knowing, so a node can act on a lease or leadership it has already lost.
- We usually design for **crash-recovery** failures in a **partially synchronous** network, not Byzantine ones.

### Quick self-check

A service holds a lock in Redis with a 10-second expiry. It checks that the lock is still held, then writes to the database. Occasionally, two instances write conflicting data at the same moment, even though "only one can hold the lock." Name **two** distributed-systems problems from this concept that can cause it.

*(Answer: First, a **process pause**: the instance checks the lock, then a **GC pause** (or VM pause or CPU throttling) lasting longer than 10 seconds happens. The lock **expires**, a second instance takes it, and the first one wakes up and **writes anyway**, still believing it holds the lock. Second, **clock problems**: the expiry depends on time, and if the Redis server's clock **jumps forward**, the lock can expire early. Network **delay** can do the same, if the write request is held up in transit and arrives after the lock has moved. The fix is a **fencing token** checked by the database (Concept 7), not a better lock check.)*

## Concept 2 (Part 1 of 2): Time and Ordering, Happened-Before and Lamport Clocks

### The idea in one line

Since machines can't agree on the exact time, distributed systems order events by **cause and effect** instead: if event A **could have influenced** event B, then A comes first. A **logical clock** is a simple counter that captures exactly that.

### Simple example: a group chat in the wrong order

In a family group chat:

- Mum writes: "**Shall we order pizza tonight?**"
- Your brother replies: "**Yes! Pepperoni please.**"

But on your phone, because of a slow network, you see:

```
Brother:  Yes! Pepperoni please.
Mum:      Shall we order pizza tonight?
```

The **answer appears before the question**. It reads like nonsense. Sorting by each phone's clock doesn't help either: if your brother's phone clock is a minute behind, his reply would **still** look earlier than Mum's question.

What the app really needs is: "**the reply was written after the question was seen, so it must come after it**." That's ordering by **cause and effect**, and it doesn't need any clock to be right.

### Why ordering matters in real systems

| Situation | If the order is wrong |
|---|---|
| **Deposit, then withdraw** | The withdrawal is applied first and rejected for "insufficient funds" |
| **Create, then delete** a record | The delete arrives first (nothing to delete), then the create brings the record **back to life** |
| **Set price to 500, then to 450** | The final price is 500 instead of 450 |
| **Comment, then a reply to it** | The reply shows above the comment it answers |
| **Config change A, then B** | Servers end up with different final configs |

Day 8 handled one version of this (ordering **within a Kafka partition**). Today's question is bigger: **how do separate machines agree on an order at all?**

### Why physical clocks can't do the job

Concept 1 showed that clocks **drift**, **jump**, and are synced only to within **milliseconds**. That means:

| What you'd like | What physical clocks give you |
|---|---|
| "Event A at 10:00:00.001 happened before event B at 10:00:00.003" | Not trustworthy. A 2 ms gap is **smaller than the clock error** |
| A timestamp taken later is always bigger | **No.** A clock correction can move time **backwards** |
| Every machine agrees on "now" | **No.** Each machine has its own "now" |

**One famous exception:** Google's **Spanner** uses **TrueTime**: GPS receivers and atomic clocks in every data centre, plus an API that returns time as an **interval** ("now is between T1 and T2"). Before committing, Spanner **waits out the uncertainty** (a few milliseconds), so timestamps are guaranteed to be in the right order. It works, but it needs special hardware and adds a wait to every write. Most systems use **logical clocks** instead.

### The happened-before relation

In 1978, Leslie Lamport defined what "before" should mean in a distributed system. Event A **happened before** event B (written **A → B**) if:

1. **Same machine:** A and B happen on the same node, and A happens first in that node's own sequence.
2. **Message:** A is **sending** a message, and B is **receiving** that same message.
3. **Chain:** A → C and C → B, then A → B.

If **neither** A → B nor B → A, the two events are **concurrent** (written A ‖ B). Concurrent doesn't mean "at exactly the same instant." It means **neither could have known about the other**.

```
           a1          a2
Node A  ───●───────────●──────────────────→
            \
             \ message m1
              ↘
Node B  ───────●───────●──────────────────→
               b1       b2
                         \
                          \ message m2
                           ↘
Node C  ──●─────────────────●─────────────→
          c1                c2

a1 → b1  (a1 sent m1, b1 received it)
b1 → b2  (same node)
b2 → c2  (message m2)
so a1 → c2  (chain)

c1 ‖ a1, c1 ‖ b1, c1 ‖ b2  (no path of messages connects them: concurrent)
```

**The key insight:** "before" only means something if **information could have flowed** from one event to the other. If it couldn't, there is **no true order**, and pretending there is one (with timestamps) is guessing.

### Lamport clocks

A **Lamport clock** is a **single counter per node** that follows three rules:

1. **Before each local event**, add 1 to your counter.
2. **When sending** a message, add 1 and **attach your counter** to the message.
3. **When receiving** a message, set your counter to **max(your counter, the message's counter) + 1**.

#### A worked example

```
            [1]               [2]
Node A  ─────●─────────────────●───────────────────────→
              \  send m1 (carries 1)
               \
                ↘ receive: max(0, 1) + 1 = 2
Node B  ─────────●───────────●──────────────────────────→
                [2]          [3]  send m2 (carries 3)
                               \
                                \
                                 ↘ receive: max(1, 3) + 1 = 4
Node C  ───●──────────────────────●─────────────────────→
          [1]                    [4]
```

Notice:

- Node C's first event got **1**, because nothing had reached C yet.
- When C receives m2 (counter 3), it **jumps** to 4. It now "knows" it is after everything that led to m2.
- The receiving event always gets a **bigger** number than the sending event.

#### In Java

```
public class LamportClock {
    private final AtomicLong counter = new AtomicLong(0);

    // Rule 1 and 2: a local event, or sending a message
    public long tick() {
        return counter.incrementAndGet();
    }

    // Rule 3: receiving a message that carries the sender's counter
    public long onReceive(long received) {
        return counter.updateAndGet(local -> Math.max(local, received) + 1);
    }
}

// Sending: attach the counter as a message header
long ts = clock.tick();
ProducerRecord<String, String> rec = new ProducerRecord<>("events", key, payload);
rec.headers().add("lamport", Long.toString(ts).getBytes());
kafka.send(rec);

// Receiving: move our clock past the sender's
long sent = Long.parseLong(new String(rec.headers().lastHeader("lamport").value()));
long ts = clock.onReceive(sent);
```

#### Turning it into a total order

Two events on different nodes can get the **same** counter (Node A's first event and Node C's first event both got 1). To get one agreed order across the whole system, break ties with the **node ID**:

```
Order by (counter, nodeId):
(1, A) < (1, C) < (2, A) < (2, B) < (3, B) < (4, C)
```

Every node that sees the same events will sort them **the same way**. That's useful whenever all nodes must process things in one agreed order, like a queue for a shared resource.

### What Lamport clocks guarantee, and what they don't

|   |   |
|---|---|
| **Guaranteed** | If **A → B**, then **L(A) < L(B)**. Cause always gets a smaller number than effect |
| **Not guaranteed** | If **L(A) < L(B)**, you **can't** conclude A → B. They might be **concurrent** |

Using the example above: c1 has counter **1** and b2 has counter **3**, so 1 < 3. But c1 and b2 are **concurrent**: no message connects them. The Lamport clock **can't tell you that**.

| Question | Can a Lamport clock answer it? |
|---|---|
| "Give me **one order** that respects cause and effect" | **Yes** |
| "Did A **cause** B, or were they **independent**?" | **No** |
| "Did two users **edit the same thing at the same time** (a conflict)?" | **No** |

That last question matters a lot for databases that accept writes on several nodes (Day 5's multi-leader and leaderless replication). To **detect conflicts**, you need **vector clocks** (Part 2).

### Where logical ordering shows up in practice

You've already used simpler versions of this idea:

| Where | The logical clock |
|---|---|
| **Version column** (optimistic locking, Day 3 and Day 20) | `version` goes up by 1 on every update. A write with an old version is rejected |
| **Event** **`aggregateVersion`** (Day 9) | A counter per entity. Consumers ignore events older than what they've seen |
| **Kafka offsets** (Day 8) | A counter per partition. It defines the order within the partition |
| **Raft terms** (Concept 3) | A counter that goes up with every election. A message from an older term is ignored |
| **Fencing tokens** (Concept 7) | A counter that goes up every time a lock is granted. Storage rejects smaller tokens |

The common trick: when **one place** (a single leader, a single partition, a single database row) hands out the numbers, a simple counter gives you a **reliable order with no clocks at all**. Lamport clocks extend that to **many** nodes handing out numbers independently.

### Before/after: how an answer sounds

**Before**

> "Each service stamps events with the current time, and consumers sort them by timestamp."

The interviewer will ask, "What about clock skew?"

**After**

> "I won't order events across services by wall-clock time, because clocks can be skewed by milliseconds or jump backwards, which is bigger than the gap between related events. For one entity, the owning service increments a version number on each change, and consumers apply events in version order and ignore stale ones. Where several nodes generate events that must be ordered consistently, I'd use Lamport clocks with a node-ID tie-break, which guarantees that a cause is always ordered before its effect. If we also need to detect conflicting concurrent updates, Lamport clocks aren't enough, so I'd use vector clocks or route all writes for a key through one leader."

### Remember this

- Order events by **cause and effect** (happened-before), not by wall-clock time.
- **A → B** if they're on the same node in sequence, or A sends a message B receives, or there's a chain between them. Otherwise they're **concurrent**.
- **Lamport clock:** add 1 per event, attach the counter to messages, and on receive take **max + 1**.
- **(counter, nodeId)** gives one **total order** that every node agrees on.
- If A → B, then L(A) < L(B). The **reverse isn't true**: Lamport clocks **can't detect concurrency or conflicts**.
- **TrueTime** (Spanner) makes physical time safe with special hardware and a commit wait. Most systems use logical clocks.
- **Version numbers, offsets, terms, and fencing tokens** are all logical clocks in disguise.

### Quick self-check

Two users edit the same document on different servers. Server A's edit has Lamport timestamp 7, and server B's edit has Lamport timestamp 9. A teammate says, "B's edit happened after A's, so B should simply overwrite A." Is that safe to conclude?

*(Answer: **No.** A Lamport clock only guarantees that **if** A's edit caused B's, then 7 < 9. The **reverse doesn't hold**: 7 < 9 can also happen when the two edits were **concurrent**, meaning neither server had seen the other's edit. In that case, overwriting **silently loses** A's change. To tell "B came after A" apart from "they conflicted," you need **vector clocks** (Part 2), or you must send all edits for the document through **one leader** that orders them.)*

## Concept 2 (Part 2 of 2): Vector Clocks, Detecting Conflicts, and What Real Systems Use

### The idea in one line

A **vector clock** keeps **one counter per node** instead of one counter overall, so it can tell the difference between "B happened after A" and "**A and B happened independently**" (a **conflict**). Real systems pick between vector clocks, hybrid clocks, special hardware, or a single leader, depending on what they need.

### Simple example: two people editing a shared shopping list

You and your partner share a shopping list on two phones that sync **when they're online**.

- The list says: **milk, bread**.
- On the train with no signal, **you** add **eggs**.
- At the same time, at home, **your partner** removes **bread** and adds **rice**.
- Both phones come online and sync.

What should the list be? Neither edit came "after" the other: you **didn't see** each other's changes. A Lamport clock would give one edit a bigger number and **throw the other away**. What you actually want is for the app to say: "**These two changes happened independently. Let's combine them**": **milk, eggs, rice**.

To do that, the app must first **detect** that the edits were concurrent. That's exactly what vector clocks are for.

### How a vector clock works

Each node keeps a **list of counters, one for every node** (a vector), written like `[A:2, B:0, C:1]`.

**The rules:**

1. **Before a local event**, add 1 to **your own** entry.
2. **When sending**, attach your **whole vector** to the message.
3. **When receiving**, take the **element-wise maximum** of your vector and the received one, then add 1 to **your own** entry.

#### A worked example

```
                [A:1,B:0,C:0]                 [A:2,B:0,C:0]
Node A  ──────────────●─────────────────────────────●───────────────→
                       \ send
                        \
                         ↘ receive: max([0,0,0],[1,0,0]) → [1,0,0], then B+1
Node B  ───────────────────●───────────────●─────────────────────────→
                     [A:1,B:1,C:0]   [A:1,B:2,C:0]

Node C  ────●───────────────────────────────────────────────────────→
       [A:0,B:0,C:1]
```

The vectors now **record exactly what each event knew about**. B's events know about A's first event (A:1), but nothing about C.

### Comparing two vector clocks

To compare vectors V and W, look at **every entry**:

| Result | Rule | Meaning |
|---|---|---|
| **V before W** | Every entry in V ≤ the same entry in W, and at least one is smaller | V **happened before** W. W already includes V's changes |
| **V after W** | The reverse | V includes W's changes |
| **Equal** | All entries the same | The same version |
| **Concurrent** | Some entries bigger in V, **others bigger in W** | **Neither knew about the other. This is a conflict** |

Examples from the diagram:

```
[A:1,B:0,C:0] vs [A:1,B:2,C:0]   → every entry ≤, one smaller   → BEFORE
[A:2,B:0,C:0] vs [A:1,B:2,C:0]   → A bigger on left, B bigger on right → CONCURRENT
[A:0,B:0,C:1] vs [A:1,B:2,C:0]   → C bigger on left, A and B bigger on right → CONCURRENT
```

This is the thing Lamport clocks **couldn't** do: vector clocks can say "**these two are concurrent**" for certain.

### In Java

```
public class VectorClock {
    private final Map<String, Long> counters = new HashMap<>();

    public void tick(String nodeId) {                       // rules 1 and 2
        counters.merge(nodeId, 1L, Long::sum);
    }

    public void onReceive(String nodeId, VectorClock other) { // rule 3
        other.counters.forEach((n, c) -> counters.merge(n, c, Math::max));
        tick(nodeId);
    }

    public Order compareTo(VectorClock other) {
        boolean someLess = false, someGreater = false;
        Set<String> nodes = new HashSet<>(counters.keySet());
        nodes.addAll(other.counters.keySet());
        for (String n : nodes) {
            long mine = counters.getOrDefault(n, 0L);
            long theirs = other.counters.getOrDefault(n, 0L);
            if (mine < theirs) someLess = true;
            if (mine > theirs) someGreater = true;
        }
        if (someLess && someGreater) return Order.CONCURRENT;
        if (someLess)                return Order.BEFORE;
        if (someGreater)             return Order.AFTER;
        return Order.EQUAL;
    }

    public enum Order { BEFORE, AFTER, EQUAL, CONCURRENT }
}
```

### Where vector clocks are used: conflicts in replicated databases

Recall Day 5: **multi-leader** and **leaderless** databases accept writes for the same key on **different replicas**. Those writes can be concurrent. Databases in this family keep a **version vector** for each key: one counter per **replica** that has written it.

#### The shopping-cart example (from Amazon's Dynamo paper)

```
Cart starts:  {milk}                          version [R1:1]

Client X, via replica R1:  add eggs  → {milk, eggs}         [R1:2]
Client Y, via replica R2:  add rice  → {milk, rice}         [R1:1, R2:1]
   (Y had read the [R1:1] version, so it hadn't seen the eggs)

Compare [R1:2] vs [R1:1, R2:1]:
   R1: 2 > 1,   R2: 0 < 1   → CONCURRENT → keep BOTH as "siblings"

Next read returns both versions:
   {milk, eggs} [R1:2]   and   {milk, rice} [R1:1, R2:1]
Application merges them:  {milk, eggs, rice}
Writes back with a vector that covers both:  [R1:3, R2:1]
```

No write was lost. The database **noticed** the conflict and handed **both versions** to the application to merge.

#### What to do once you've found a conflict

| Strategy | How it works | Trade-off |
|---|---|---|
| **Last write wins (LWW)** | Keep the one with the bigger timestamp. Throw the other away | **Simple.** But it **silently loses** one write (Concept 1). Fine for caches and "latest value" data |
| **Keep siblings, let the app merge** | Return all concurrent versions. The app combines them (union of cart items) | **No loss.** Every app must write merge logic. Deleted items can **come back** if the merge is a plain union |
| **Ask the user** | Show both versions: "Which one do you want?" | Right for documents and contacts. Annoying if it happens often |
| **CRDTs** (conflict-free replicated data types) | Data types designed so **any** order of merges gives the same result (counters, sets, text editing) | **Automatic and correct.** Limited to the types available. Used in collaborative editors and Riak and Redis Enterprise data types |

A famous lesson from the Dynamo paper: a **deleted** cart item could **reappear**, because merging "cart without the item" with an older "cart with the item" by union brings it back. Correct merging needs **tombstones** (a record that says "this was deleted") or a proper CRDT.

### The catch: vector clocks get big

A vector has **one entry per node that ever wrote**. That's fine for 3 or 5 replicas, but:

| Problem | Example |
|---|---|
| **Many writers** | If you track **clients** instead of replicas, a popular key could carry **thousands** of entries |
| **Nodes come and go** | Old entries for nodes that left the cluster stay forever |
| **Every message and every stored value carries the vector** | More storage and more bandwidth |

**Fixes:** track **replicas, not clients** (version vectors), **prune** old entries (with a small risk of a false "concurrent" result), or use **dotted version vectors** (a more precise variant used by Riak).

This size cost is one reason many databases **don't** use vector clocks. **Cassandra**, for example, uses **timestamps with last write wins** per column. It's simpler and faster, and it accepts that a concurrent write can be lost.

### Hybrid logical clocks (HLC): the best of both

Wall-clock time is easy to read and query by ("show orders from 10:00 to 11:00"), but unsafe for ordering. Lamport clocks are safe for ordering, but their numbers mean nothing to a human. A **hybrid logical clock** combines them:

```
HLC timestamp = (physical time in ms, logical counter)

e.g. (1764400000123, 0), (1764400000123, 1), (1764400000124, 0)
```

**The idea, simply:**

- Normally the timestamp is **just the wall-clock time** (counter 0).
- If the clock **hasn't moved** (or has gone backwards), or a message arrives with a **bigger** timestamp, keep the bigger time and **add 1 to the counter** instead.
- Like Lamport clocks, it guarantees **cause gets a smaller timestamp than effect**.
- Unlike Lamport clocks, the timestamp stays **close to real time**, so you can still query by time.

| Used by | For |
|---|---|
| **CockroachDB** | Transaction timestamps across nodes |
| **YugabyteDB** | The same |
| **MongoDB** | Its "cluster time" for causal consistency |

HLC is still not a fix for **conflicts**: like Lamport clocks, it gives an order, not a "these were concurrent" signal. These databases use HLC **together with** consensus (Concept 3) and conflict checks in their transaction layer.

### Which approach should you use?

| Approach | Orders events? | Detects concurrent conflicts? | Cost | Typical use |
|---|---|---|---|---|
| **Single leader + version numbers** | **Yes, exactly** | Not needed: the leader **serialises** all writes | Lowest. But the leader is a bottleneck and needs failover | **Most systems.** Postgres, Kafka partitions, Raft-based stores |
| **Wall-clock + LWW** | Roughly | **No.** Silently loses one | Very low | Caches, metrics, "latest value" data (Cassandra by default) |
| **Lamport clock** | **Yes** (consistent with cause and effect) | **No** | Low | Total ordering across nodes, mutual exclusion algorithms |
| **Vector clock / version vector** | Partial order | **Yes** | Grows with the number of writers | Multi-leader and leaderless stores (Dynamo-style, Riak), offline sync |
| **Hybrid logical clock** | **Yes**, and close to real time | **No** | Low | Distributed SQL (CockroachDB, YugabyteDB), MongoDB |
| **TrueTime** | **Yes**, with real time | Not needed | **Special hardware** and a commit wait | Google Spanner |

**The practical rule:**

- If you can, **route all writes for a key through one leader** and use **version numbers**. That's simple and exact, and it's what Day 5's leader-follower replication does.
- If the system must accept writes in **several places at once** (multi-region active-active, offline mobile apps), you need **conflict detection** (version vectors) and a **merge strategy** (siblings or CRDTs), or you must accept **LWW's data loss**.

### Before/after: how an answer sounds

**Before**

> "Both regions accept writes, and we'll use timestamps to keep the latest version."

That silently loses concurrent writes.

**After**

> "If both regions accept writes for the same cart, two updates can be concurrent, and last-write-wins by timestamp would silently drop one, especially with clock skew. So each cart carries a version vector with one entry per region. When a write arrives, we compare vectors: if the new one dominates, it replaces the old one, and if they're concurrent, we keep both as siblings and merge them, using a set CRDT with tombstones so deleted items don't come back. For data where losing a concurrent update is acceptable, like a last-seen timestamp, plain LWW is fine. And for anything like payments, I'd avoid multi-region writes entirely and route each account to a single leader with version numbers."

### Remember this

- A **vector clock** keeps **one counter per node**: tick your own on each event, send the whole vector, and on receive take the **element-wise max** and tick.
- Comparing vectors gives **before, after, equal, or concurrent**. **Concurrent = conflict.**
- Lamport clocks **can't** detect concurrency. Vector clocks **can**.
- Databases keep **version vectors** per key (one entry per replica) to find conflicting writes.
- Once you find a conflict: **LWW** (loses data), **keep siblings and merge**, **ask the user**, or use **CRDTs**. Use **tombstones** so deletes survive merges.
- Vector clocks **grow** with the number of writers. Track replicas, not clients.
- **Hybrid logical clocks** give an order that respects cause and effect **and** stays close to real time (CockroachDB, MongoDB).
- The simplest correct option is usually **one leader per key + version numbers**.

### Quick self-check

A note-taking app syncs between a phone and a laptop that can both edit offline. Note 12 has version vector `[phone:3, laptop:5]` on the server. The phone uploads an edit with `[phone:4, laptop:5]`, and then the laptop uploads an edit with `[phone:3, laptop:6]`. What should the server do with each upload?

*(Answer: **The phone's upload** `[phone:4, laptop:5]` vs the server's `[phone:3, laptop:5]`: every entry is ≥ and one is bigger, so it **comes after** the server's version. Accept it as the new version. **The laptop's upload** `[phone:3, laptop:6]` vs the new server version `[phone:4, laptop:5]`: phone is bigger on the server, laptop is bigger in the upload, so they're **concurrent**. Neither device saw the other's edit. The server must **not** overwrite: it should keep **both versions** and either **merge** them (for example, with a text CRDT) or show the user a "conflicting copy." The merged result gets a vector covering both, such as `[phone:4, laptop:6]`.)*

### Concept 2 recap: Time and Ordering (both parts)

- **Part 1:** physical clocks can't order events across machines, so use **happened-before**. **Lamport clocks** (max + 1) give an order that respects cause and effect, plus a **total order** with a node-ID tie-break, but they **can't detect concurrency**.
- **Part 2:** **vector clocks** (one counter per node) **detect conflicts**. Resolve them with **LWW, siblings, the user, or CRDTs**. **Hybrid logical clocks** stay close to real time, and **TrueTime** uses hardware. The simplest correct choice is usually **one leader per key with version numbers**.

## Concept 3 (Part 1 of 2): Consensus with Raft, Leader Election and Terms

### The idea in one line

**Consensus** means getting a group of machines to **agree on one answer** (who the leader is, or what the next entry in a log is) even when some of them crash or can't be reached. **Raft** does it by **electing one leader with a majority vote** and numbering each leadership period with a **term**.

### Simple example: a committee electing a chair

A committee of **5 members** must keep **one official set of minutes**. They agree on these rules:

- There is **one chair** at a time. Only the chair writes the minutes.
- The chair **checks in regularly** ("I'm still here").
- If a member hears **nothing from the chair** for a while, they call an election: "**Meeting 8: vote for me.**"
- A candidate needs **3 of the 5 votes** (a majority). Each member votes **once per meeting number**.
- Anyone who hears about a **higher meeting number** accepts that they're behind and follows the new chair.

Why does this work? Because **two different candidates can't both get 3 votes out of 5 in the same meeting**: that would need 6 votes. So there's **never more than one chair per meeting number**, even if members disagree about what's going on.

The committee is a **Raft cluster**. The chair is the **leader**. The meeting number is the **term**. "3 of 5" is the **majority quorum**.

### Why we need consensus at all

Many systems need **one agreed answer** that must stay correct even when machines fail:

| Need | Example |
|---|---|
| **Who is the leader?** | Which database node accepts writes. Which Kafka controller manages the cluster |
| **What is the configuration?** | Which nodes are in the cluster, and who owns which shard |
| **Who holds a lock?** | Only one instance should run tonight's billing job |
| **What happened, in what order?** | A replicated log of changes that every replica applies in the same order |
| **Is this name taken?** | Unique usernames, unique IDs |

Doing this with a single machine is easy, but that machine is a **single point of failure**. Doing it with several machines means they must **agree**, despite everything from Concept 1: lost messages, pauses, partitions, and no shared clock.

**Where Raft (or something very similar) runs today:**

| System | What it uses consensus for |
|---|---|
| **etcd** | The data store behind **Kubernetes**: all cluster state |
| **Consul** | Service discovery and configuration (Day 12) |
| **Kafka (KRaft mode)** | Cluster metadata, replacing ZooKeeper |
| **CockroachDB, TiKV, YugabyteDB** | Each data range is its own Raft group |
| **RabbitMQ quorum queues** | Replicating queue contents safely |
| **ZooKeeper** | Uses **ZAB**, a protocol in the same family |

You'll rarely **write** Raft yourself. You'll use systems built on it, and interviewers expect you to explain **what they guarantee** and **what happens during failures**.

### Majorities: the heart of it

Raft makes every important decision with a **majority** of the cluster. The reason is simple:

> **Any two majorities of the same group always share at least one member.**

So if one majority voted for leader X in term 5, **no other** majority can vote for leader Y in term 5: they'd need a member who voted twice, and each member votes **once per term**.

| Cluster size | Majority needed | Failures it can survive | Notes |
|---|---|---|---|
| 1 | 1 | **0** | No fault tolerance |
| 2 | 2 | **0** | Worse than 1: either node failing stops everything |
| **3** | 2 | **1** | The common minimum for production |
| 4 | 3 | **1** | No better than 3, and one more node to run |
| **5** | 3 | **2** | Common for important clusters (etcd, ZooKeeper) |
| 7 | 4 | **3** | Rare. Every write waits for 4 nodes |

**That's why clusters use odd sizes:** adding a fourth node raises the majority from 2 to 3 without surviving any extra failure. And bigger isn't always better: every decision waits for a majority, so **7 nodes are slower than 5**.

### The three roles

Every Raft node is always in one of three roles:

```
                    election timeout,
                    start an election
        ┌──────────┐ ─────────────────→ ┌───────────┐
start → │ FOLLOWER │                    │ CANDIDATE │ ──┐ timeout again
        └──────────┘ ←───────────────── └───────────┘ ←─┘ (split vote): retry
             ↑         sees a leader or        │
             │         a higher term           │ wins a majority of votes
             │                                 ▼
             │   sees a higher term     ┌───────────┐
             └───────────────────────── │  LEADER   │
                                        └───────────┘
```

| Role | What it does |
|---|---|
| **Follower** | Passive. Accepts entries and heartbeats from the leader, and votes in elections. **Every node starts here** |
| **Candidate** | A follower that hasn't heard from a leader, and is asking for votes |
| **Leader** | Handles **all client writes**, replicates them to followers, and sends **heartbeats**. At most **one per term** |

### Terms: Raft's logical clock

Time in Raft is divided into **terms**, numbered 1, 2, 3, and so on. Each term starts with an election.

```
 Term 1           Term 2            Term 3     Term 4
├──election──┬─ leader A ─────┤election┬─ leader C ──┤elect.├election┬─ leader B ─→
             │ normal work    │        │ normal work │ split vote,   │
                                                       no leader
```

| Rule | Why |
|---|---|
| Every message carries the sender's **term** | So everyone can spot stale information |
| If a node sees a **higher term**, it **updates its term and becomes a follower** | An old leader that comes back immediately steps down |
| If a node gets a message with a **lower term**, it **rejects it** | Messages from a dead or old leader can't do damage |
| A node votes **at most once per term** | That's what makes "one leader per term" true |

Terms are exactly the **logical clock** idea from Concept 2: a counter that only goes up, so "newer" is always clear, **without any wall-clock time**.

### Heartbeats and election timeouts

- The leader sends **heartbeats** (empty append messages) to every follower, for example every **50 ms**.
- Each follower has an **election timeout**: if it hears **nothing** from a leader for that long, it starts an election.
- The timeout is **random** for each node, for example somewhere between **150 and 300 ms**.

**Why random?** If every follower used the same timeout, they'd all become candidates **at the same moment**, all vote for themselves, and nobody would win (a **split vote**), over and over. Randomness means one node usually wakes up **first**, asks for votes, and wins before the others even start.

| Setting | Typical value | Trade-off |
|---|---|---|
| Heartbeat interval | Tens of ms | Shorter = faster failure detection, more network traffic |
| Election timeout | 10x the heartbeat or more (e.g. 150 to 300 ms in the paper; often 1 s or more in real deployments) | Shorter = faster failover, but more **false elections** caused by GC pauses or slow networks (Concept 1) |

The rule: **heartbeat interval ≪ election timeout ≪ the average time between real failures**.

### An election, step by step

1. A follower's election timeout fires: no heartbeat arrived in time.
2. It **increases its term** by 1, becomes a **candidate**, and **votes for itself**.
3. It sends **RequestVote** (with its term and how up to date its log is) to every other node.
4. Each node votes **yes** if:
    - it **hasn't voted yet** in this term, **and**
    - the candidate's log is **at least as up to date** as its own (Part 2 explains why this matters).
1. If the candidate gets a **majority**, it becomes **leader** and sends heartbeats immediately, so nobody else starts an election.
2. If it hears from a **valid leader** with an equal or higher term, it steps back to **follower**.
3. If nobody wins (a split vote), each candidate **waits a new random timeout** and tries again with a **higher term**.

### Practice task: a 5-node cluster where the leader dies

This is today's first practice task. Nodes A to E, **A is leader in term 4**, majority = 3.

```
t = 0 ms      A (leader, term 4) sends heartbeats every 50 ms. All is well.

t = 10 ms     A crashes (hardware failure). Heartbeats stop.

              Followers' random election timeouts:
                B: 210 ms   C: 160 ms   D: 280 ms   E: 190 ms

t = 170 ms    C times out first.
              C: term 4 → 5, becomes CANDIDATE, votes for itself (1 vote)
              C sends RequestVote(term 5) to A, B, D, E

t = 172 ms    B, D, E: "term 5 is new to me, I haven't voted in term 5,
              and C's log is at least as up to date as mine" → vote YES
              A: down, no reply

t = 173 ms    C has 4 votes (C, B, D, E) ≥ 3 → C is LEADER for term 5
              C sends heartbeats right away. B, D, E reset their timers.
              E's timer (190 ms) never fires: it heard from C in time.

t = 173 ms+   Clients that were talking to A time out, retry,
              and are redirected to C (the new leader).

Later         A restarts. It still thinks it's leader of term 4.
              It sends a heartbeat with term 4 → followers reply "term 5"
              → A sees the higher term, becomes a FOLLOWER of C.
```

**What to say in an interview:**

- **Failover time** ≈ the election timeout plus one round of votes: here, under 200 ms. With real-world timeouts it's typically **1 to 10 seconds**.
- During that gap, **writes fail or wait** (the system chooses consistency over availability, like CP in Day 4's CAP).
- The cluster **still works with A down**: 4 of 5 nodes are up, and only 3 are needed. It would survive **one more** failure too.
- **Requests sent to A just before it crashed** may or may not have been committed. Clients must **retry with idempotency keys** (Concept 1, again).

### What about a network partition?

Same cluster, but this time **A (the leader) and B** get cut off from **C, D, and E**:

```
   [A leader, term 4] ── [B]    ╳╳╳ partition ╳╳╳    [C] ── [D] ── [E]
        minority (2 nodes)                               majority (3 nodes)
```

| Side | What happens |
|---|---|
| **Majority side (C, D, E)** | They stop hearing heartbeats, hold an election, and one of them (say D) becomes **leader for term 5**. Writes **succeed**, because D can reach a majority (3) |
| **Minority side (A, B)** | A **still believes** it's leader of term 4. It accepts writes, but can only reach **2 nodes**, not 3. So **nothing it receives is ever committed**. Clients get timeouts |
| **When the partition heals** | A sees **term 5**, steps down, and its **uncommitted** entries are discarded and replaced with D's log |

So even though, for a while, **two nodes think they're the leader**, **only one of them can actually commit anything**. This is how Raft stays safe during split brain, and Concept 4 goes deeper into it.

### Before/after: how an answer sounds

**Before**

> "We'll have three coordinator nodes, and if the main one dies, another takes over."

The interviewer will ask, "How do they agree on which one takes over, and what if the old one comes back?"

**After**

> "The coordinators form a 3-node Raft group, using etcd. One is elected leader by majority vote, and each leadership period has a term number. If followers miss heartbeats for a randomised election timeout, one becomes a candidate with a higher term and needs 2 of 3 votes, so there can never be two leaders in the same term. If the old leader comes back, it sees the higher term and steps down. In a partition, only the side with a majority can elect a leader and commit writes, so the minority side can't cause divergence. Three nodes tolerate one failure, and five would tolerate two. Failover takes roughly one election timeout, a second or two in practice, during which writes wait, and clients retry with idempotency keys."

### Remember this

- **Consensus** = several machines agreeing on one answer despite failures. **Raft** does it with **one elected leader** and **majority votes**.
- **Any two majorities overlap**, so there can't be two winners in the same term.
- **3 nodes survive 1 failure. 5 survive 2.** Use **odd** sizes. Bigger clusters are slower.
- Roles: **follower → candidate → leader**. Everyone starts as a follower.
- **Terms** are a logical clock: higher term wins, lower-term messages are rejected, and **one vote per term**.
- Leaders send **heartbeats**. A follower that misses them for a **randomised** election timeout starts an election. Randomness avoids split votes.
- In a **partition**, only the **majority side** can elect a leader and commit. A leader stuck in the minority **can't commit anything**.
- You'll usually **use** Raft through **etcd, Consul, Kafka KRaft, or CockroachDB**, not build it.

### Quick self-check

A team runs a **4-node** Raft cluster, "so we can survive 2 failures." Two nodes fail, and the cluster stops accepting writes. Why, and what should they have done?

*(Answer: A 4-node cluster needs a **majority of 3** to elect a leader and commit writes. With **2 nodes down**, only **2 remain**, which is **not a majority**, so no leader can be elected and nothing can commit. A 4-node cluster survives only **1** failure, the same as a 3-node cluster. To survive **2 failures**, they needed **5 nodes** (majority 3). Odd sizes are the rule: 3 nodes for 1 failure, 5 for 2, 7 for 3.)*

## Concept 3 (Part 2 of 2): Raft Log Replication, Commits, and Safe Reads

### The idea in one line

Once elected, the Raft leader puts every change into an **ordered log**, copies it to the followers, and treats an entry as **committed** only when a **majority** has stored it. Committed entries are **never lost**, even if the leader dies a moment later.

### Simple example: the committee's minutes

Back to the committee from Part 1. The chair now writes the **minutes**:

- The chair writes a new line: "**Item 7: approve the budget.**" It's only a **draft** at first.
- The chair sends the draft line to every member. Each member **copies it into their own notebook** and says "got it."
- Once **3 of the 5** have it written down, the chair marks it **official** and tells everyone.
- If the chair falls ill tomorrow, the new chair will be someone who **has every official line**, so nothing official is ever lost.
- A member who missed a meeting gets the **missing lines** copied over, in order, until their notebook matches.

The notebooks are the **logs**. "Official" means **committed**. The rule about who can become chair is Raft's **election restriction**.

### The replicated log

Every node keeps a **log**: a numbered list of entries. Each entry holds:

| Field | Meaning |
|---|---|
| **Index** | Its position in the log: 1, 2, 3... |
| **Term** | The term in which a leader created it |
| **Command** | The change itself, such as `SET x = 5` or `put /config/db-url` |

Every node applies committed entries **in index order** to its own copy of the data (its **state machine**). Same entries, same order, so **every node ends up with the same data**. This idea is called **state machine replication**.

```
Index:     1        2        3        4        5
Leader:  [t1 x=1][t1 y=2][t2 x=3][t3 z=7][t3 y=9]
Node B:  [t1 x=1][t1 y=2][t2 x=3][t3 z=7][t3 y=9]
Node C:  [t1 x=1][t1 y=2][t2 x=3][t3 z=7]
Node D:  [t1 x=1][t1 y=2][t2 x=3]
Node E:  [t1 x=1][t1 y=2]
                                   ↑
             commit index = 4: entries 1-4 are on a majority (A, B, C) → committed
             entry 5 is only on A and B (2 of 5) → NOT committed yet
```

### How a write flows

```
Client ──"SET x = 3"──→ Leader
                          1. append to own log (index 6, term 3), not committed
                          2. send AppendEntries(index 6) to all followers, in parallel
                                ├──→ B: stores it, replies OK
                                ├──→ C: stores it, replies OK
                                ├──→ D: slow ...
                                └──→ E: down
                          3. leader + B + C = 3 of 5 → MAJORITY → entry 6 is COMMITTED
                          4. leader applies x = 3 to its state machine
                          5. reply "OK" to the client
                          6. next heartbeat tells followers "commit index is now 6",
                             so they apply it too
```

**Key points:**

| Point | Why it matters |
|---|---|
| The leader waits for a **majority**, not everyone | One slow or dead follower **doesn't slow down** writes |
| The client gets "OK" **only after commit** | An acknowledged write is on a majority, so it **survives** any minority failing |
| Each write costs **one round trip** to the fastest majority | That's the **latency** of a Raft write: about 1 ms in one data centre, **tens of ms** across regions |
| Followers apply entries **after** they learn the commit index | They're always a little behind the leader, which matters for reads (below) |

### Keeping logs consistent: the consistency check

Followers can fall behind (they were down), or hold **extra** entries that were never committed (from an old leader). Raft fixes both with one simple check.

Every **AppendEntries** message carries the **index and term of the entry just before** the new ones. A follower only accepts the new entries if its own log **matches** at that point:

```
Leader sends:  "previous entry is (index 5, term 3). Here is entry 6."

Follower D has only 3 entries      → no entry at index 5 → REJECT
Leader backs up: "previous is (index 3, term 2). Here are entries 4, 5, 6."
Follower D matches at index 3      → ACCEPT, now has entries 1-6
```

And if a follower has **conflicting** entries left over from an old leader:

```
Old leader A (term 2) wrote index 4 = [t2 q=1] to follower B only, then crashed.
New leader C (term 3) has index 4 = [t3 z=7].

C sends to B: "previous is (index 3, term 2), here is index 4 = [t3 z=7]"
B: index 3 matches, but my index 4 is [t2 q=1] ≠ [t3 z=7]
   → DELETE my index 4 onwards, take the leader's version
```

**The leader's log always wins.** Followers are forced to match it. This is safe because the entry B deleted (`q=1`) was **never committed**: it was only on 2 nodes, and no client was told "OK" for it.

### The election restriction: why committed entries are never lost

Here's the rule from Part 1 that we skipped: a node **only votes** for a candidate whose log is **at least as up to date** as its own. "Up to date" means:

- the candidate's **last entry has a higher term**, or
- the **same last term**, and the candidate's log is **at least as long**.

**Why this keeps committed data safe:**

```
Entry 6 is committed → it's on a majority: say A, B, C (of 5)
A (leader) crashes.

D wants to be leader, but D doesn't have entry 6.
D needs 3 votes. It asks B, C, E.
   B and C have entry 6 → D's log is LESS up to date → they vote NO
   Only E (also missing entry 6) votes yes → D gets 2 votes → loses

Only B or C (who have entry 6) can win a majority.
```

Any majority of voters **must include at least one node** that has the committed entry (majorities overlap), and that node **refuses** to vote for anyone missing it. So **the new leader always has every committed entry**.

| Guarantee | What makes it true |
|---|---|
| **At most one leader per term** | One vote per node per term + majority needed |
| **The leader's log only grows** (it never deletes its own entries) | Leaders only append |
| **Logs that match at one point match everywhere before it** | The consistency check on every AppendEntries |
| **Committed entries are never lost** | Commit needs a majority + the election restriction |
| **Every node applies the same commands in the same order** | All of the above |

### Reads: the part people forget

Writes always go through the leader and the log. But **reads** are trickier. Which node can you read from, and will you see the latest committed value?

| Read option | How it works | Fresh? | Cost |
|---|---|---|---|
| **Read from any follower** | Return the follower's local data | **Possibly stale**: it may not have applied recent commits yet | **Cheapest**. Spreads load |
| **Read from the leader, naively** | The leader returns its local data | **Usually** fresh, but **not guaranteed**: it might be an old leader in a partition that doesn't know it's been replaced | Cheap |
| **Put the read through the log** | Treat the read as a log entry, and answer once it's committed | **Always fresh (linearizable)** | **Slow**: a full write round trip for every read |
| **ReadIndex** | The leader notes its commit index, **confirms it's still leader** with one heartbeat round to a majority, waits until that index is applied, then answers | **Always fresh** | One round of heartbeats, no log write |
| **Leader lease** | After a successful heartbeat round, the leader assumes nobody else can be elected for a short time, and answers reads locally during that time | Fresh **if clocks behave** | **Fastest** fresh option, but relies on bounded **clock drift** (Concept 1) |

**Why the "naive leader" read can be wrong:**

```
A is leader (term 4). A partition cuts A off with one follower.
The majority side elects D (term 5). A client writes x = 9 via D → committed.
Another client reads x from A → A still says x = 8 (it doesn't know about term 5).
```

That's a **stale read** from a leader that doesn't know it has been replaced. **ReadIndex** fixes it, because A can't get a majority to confirm it's still leader.

**In practice:** etcd's default reads are **linearizable** (using ReadIndex), and it offers a cheaper "**serializable**" option that can be stale. In an interview, say which one you need and why.

### Keeping the log from growing forever: snapshots

The log grows with every write. A cluster that's been running for a year can't replay **a year of entries** every time a node restarts.

- Each node periodically takes a **snapshot** of its state machine ("x=3, y=9, z=7 as of index 1,000,000") and **deletes the log entries** before it.
- A follower that's **very far behind** (or brand new) gets the **snapshot** sent over (InstallSnapshot), then the recent entries.

This is the same idea as event-sourcing snapshots from Day 9: the log is the truth, and a snapshot is a **shortcut**.

### Changing who's in the cluster

Adding or removing nodes is risky: during the change, the "old" and "new" groups might each form a majority **separately** and elect **two leaders**.

Raft handles this with **joint consensus** (decisions need a majority of **both** the old and new member lists during the switch), or, more commonly in practice, by changing **one node at a time**, which never allows two separate majorities.

**What to say in an interview:** "Membership changes go through the Raft log, one node at a time, so we never have two disjoint majorities." You won't need more depth than that.

### Raft performance at scale

| Fact | Consequence |
|---|---|
| **One leader handles every write** | A single Raft group has a **write ceiling** (often thousands to tens of thousands of writes per second, depending on the disk and batching) |
| Every write waits for **disk fsync** on a majority | Fast disks (SSDs) matter a lot |
| Every write waits for a **network round trip** to a majority | Across regions, each write costs **tens to hundreds of ms** |
| **Batching and pipelining** | Leaders group many entries into one AppendEntries, which raises throughput a lot |

**How big systems scale past one leader: multi-Raft.** CockroachDB, TiKV, and YugabyteDB split their data into **thousands of ranges** (shards, Day 5), and **each range is its own small Raft group** with its own leader. Leaders are spread across nodes, so the whole cluster's write capacity grows with the number of nodes.

```
Range 1 (keys a-f):  Raft group on nodes 1, 2, 3   leader: node 1
Range 2 (keys g-m):  Raft group on nodes 2, 3, 4   leader: node 3
Range 3 (keys n-z):  Raft group on nodes 1, 4, 5   leader: node 5
```

**What Raft is not for:** very high-volume data like click streams or metrics. Use it for **metadata, coordination, and data that must be strongly consistent**, and use partitioned, eventually consistent systems for the rest.

### Raft vs Paxos, in one paragraph

**Paxos** (also by Lamport) came first and is the classic consensus algorithm. It's proven correct but famously hard to understand and to turn into a full system. **Raft** (2014) was designed to give the **same guarantees** while being **easier to understand and implement**, mainly by having a strong leader and a clear log. Google's **Chubby** and **Spanner** use Paxos variants, while most newer open-source systems use **Raft**. In an interview, knowing Raft well is enough. Just mention that Paxos solves the same problem.

### Before/after: how an answer sounds

**Before**

> "The config is stored in etcd, which is replicated, so it's consistent."

The interviewer will ask, "What does a write actually wait for, and are reads always fresh?"

**After**

> "etcd uses Raft: every write goes to the leader, is appended to the log, and is acknowledged only once a majority of nodes have stored it, so an acknowledged write survives any minority failing. A new leader must have every committed entry, because nodes won't vote for a candidate with an older log. Each write costs one round trip to a majority plus an fsync, so I keep etcd in one region and use it only for small, important data like config and leader locks, not high-volume data. For reads, I'd use etcd's default linearizable reads for anything that decides correctness, like checking a lock, and serializable reads, which can be slightly stale, for dashboards. If we needed this kind of consistency at high volume, I'd look at multi-Raft systems like CockroachDB, which run a separate Raft group per data range."

### Remember this

- The leader appends each write to its **log**, sends it to followers, and marks it **committed** once a **majority** has stored it. Only then does the client get "OK."
- Every node applies committed entries **in the same order**, so every copy ends up identical (**state machine replication**).
- **AppendEntries carries the previous entry's index and term.** Followers that don't match are rewound and overwritten. **The leader's log always wins.**
- Uncommitted entries from an old leader **can be discarded**, and that's safe because no client was told they succeeded.
- **Election restriction:** nodes only vote for candidates whose log is **at least as up to date**, so the new leader **always has every committed entry**.
- **Reads** from followers or a naive leader can be **stale**. Use **ReadIndex** or a lease for fresh (linearizable) reads.
- **Snapshots** keep the log small. **Membership changes** happen one node at a time.
- One Raft group has a **write ceiling**. **Multi-Raft** (one group per shard) scales it out.

### Quick self-check

In a 5-node Raft cluster, the leader appends an entry, sends it out, and only **one** follower stores it before the leader crashes. The client never got a reply. A new leader is elected. Is the entry guaranteed to survive, guaranteed to be lost, or neither? What should the client do?

*(Answer: **Neither is guaranteed.** The entry was only on **2 of 5** nodes, so it was **never committed**. If the follower that has it wins the election (its log is more up to date, so it can win), the entry **survives** and gets committed in the new term. If another node wins, the entry is **overwritten** and lost. Because the client got **no reply**, it can't know which happened. It must **retry with the same idempotency key**, so if the entry did survive, the retry is recognised as a duplicate instead of being applied twice.)*

### Concept 3 recap: Consensus with Raft (both parts)

- **Part 1:** one **leader per term**, elected by **majority vote**. Terms are a logical clock. **Randomised election timeouts** avoid split votes. **Odd cluster sizes**: 3 survives 1 failure and 5 survives 2. In a partition, only the **majority side** can elect a leader and commit.
- **Part 2:** writes go into a **replicated log** and are **committed on a majority**. The **consistency check** forces followers to match the leader. The **election restriction** keeps committed entries safe. **Reads** need ReadIndex or a lease to be fresh. **Snapshots** keep the log small, and **multi-Raft** scales out.

## Concept 4: Leader Election and Split Brain

### The idea in one line

Many systems need **exactly one leader** (one database primary, one job scheduler, one controller). **Split brain** is when **two nodes both act as leader at the same time**, and it corrupts data. You prevent it with **majority quorums**, **increasing epoch numbers**, and **fencing** the old leader off.

### Simple example: two managers after the phones go down

A shop has a **manager** in charge of ordering stock, and a **deputy** who takes over if the manager is unreachable.

One morning the phone line between the office and the shop floor fails. The deputy can't reach the manager, assumes they're off sick, and **takes charge**. But the manager is fine, sitting in the office, **still in charge as far as they know**.

- Both **order stock** from the supplier. The shop gets **double deliveries**.
- Both **change prices**. Half the tills show one price, half show another.
- When the line comes back, nobody knows which decisions to keep.

Nobody did anything "wrong." Each one acted sensibly on what they could see. The **system** allowed two people to be in charge at once. That's split brain.

### Why systems want a single leader

| Leader role | Why only one |
|---|---|
| **Database primary** (Day 5) | Two primaries accept conflicting writes, and the data **diverges** |
| **Job scheduler** | Two schedulers run nightly billing **twice**, and customers are charged twice |
| **Kafka controller** | Two controllers assign partitions differently, and the cluster gets confused |
| **Partition or shard owner** | Two owners process the same messages, causing duplicates and lost ordering |
| **Lock holder** (Concept 7) | Two holders modify a shared resource at once |

A single leader makes things **simple**: one place to send writes, one place that decides order. The hard part is **replacing** the leader safely when it fails.

### How systems elect a leader

| Approach | How it works | Safe against split brain? |
|---|---|---|
| **Built-in consensus** (Raft, Concept 3) | The nodes elect a leader among themselves by majority vote | **Yes**, for the cluster's own data |
| **External coordination service** (etcd, ZooKeeper, Consul) | Candidates race to create a key with a **lease**. Whoever holds it is leader, and must keep renewing it | **Mostly.** Still needs **fencing** for the work the leader does (Concept 7) |
| **Kubernetes Lease object** | The same idea, using a Lease resource stored in etcd. Used by Kubernetes controllers themselves | Mostly, with fencing |
| **Database lock** (a row with an expiry, or an advisory lock) | Candidates try to take a lock in a shared database | Mostly. The database becomes a dependency |
| **Single Redis key with expiry** | `SET leader me NX PX 10000` | **Weak.** Redis failover and pauses can give two leaders (Concept 7) |
| **"Lowest ID wins" (bully algorithm)** | The node with the highest or lowest ID that's still reachable becomes leader | **No.** In a partition, each side picks its own |

#### Leader election with etcd, in a picture

```
1. Every instance tries:   PUT /election/scheduler = "instance-A"
                           only if the key doesn't exist, attached to a 10 s lease

2. Instance A succeeds     → A is LEADER. It renews the lease every ~3 s.
   Instances B, C fail     → they WATCH the key, waiting.

3. A crashes, or can't reach etcd → lease not renewed → after 10 s, etcd deletes the key

4. B and C see the delete, both try again → one wins (say B) → B is LEADER
```

ZooKeeper does the same with **ephemeral sequential nodes**: each candidate creates a node, the one with the **lowest sequence number** leads, and the node disappears automatically when its session ends.

#### In Java

Most Java teams don't write this themselves. Two common choices:

```
// Apache Curator (ZooKeeper)
LeaderLatch latch = new LeaderLatch(curator, "/election/billing", "instance-A");
latch.start();
latch.await();                       // blocks until this instance becomes leader
runBillingWhileLeader(latch);        // must STOP as soon as hasLeadership() is false

// Spring Integration offers the same with a LockRegistryLeaderInitiator
// (backed by a JDBC, Redis, or ZooKeeper lock registry)
```

The important line is the comment: a leader must **stop work immediately** when it loses leadership. As you'll see, it can't always know in time.

### How split brain happens

| Cause | What goes wrong |
|---|---|
| **Network partition** | Each side can't see the other, and each side elects (or keeps) its own leader |
| **A long pause** (GC, VM freeze, CPU throttling) | The leader stops renewing its lease, a new leader is chosen, and then the old one **wakes up** and carries on (Concept 1) |
| **Clock problems** | A lease is "valid for 10 s," but the leader's clock runs slow or jumps, so it **thinks** it still holds the lease |
| **Asymmetric network** | The leader can **send** to followers but not **receive** from them (or the reverse). Some nodes think it's alive, others don't |
| **Two-node clusters with automatic failover** | Each node sees the other as dead and **promotes itself** |
| **Human error** | Someone manually promotes a replica while the old primary is still running |

#### The classic case: a database failover

```
Before:   App servers ──→ [Primary P1]  ──replicates──→  [Replica R1]

Partition: P1 is cut off from the failover manager and from R1,
           but SOME app servers can still reach P1.

           Failover manager: "P1 is dead" → promotes R1 to primary

           App servers (zone 1) ──→ [P1]  still accepting writes!
           App servers (zone 2) ──→ [R1]  now also a primary, accepting writes

Result:   Order 1001 updated to SHIPPED on P1, and to CANCELLED on R1.
          When the network heals: two different histories, and no automatic
          way to merge them.
```

#### What split brain damages

| Damage | Example |
|---|---|
| **Diverged data** | Two primaries take different writes for the same rows |
| **Lost writes** | When one side is chosen as the winner, the other side's writes are **thrown away** |
| **Duplicate side effects** | Two schedulers send the same emails, charge the same cards, ship the same parcels |
| **Broken invariants** | Two seat-booking leaders each sell the last seat |

### How to prevent it (and limit the damage)

You usually need **several** of these together:

| Technique | How it helps |
|---|---|
| **Majority quorum** | A leader is only valid if a **majority** agrees. Only one side of a partition can have a majority, so only one side can elect a leader (Concept 3) |
| **Epoch / term / generation numbers** | Every new leader gets a **higher number**. Followers and storage **reject** anything from a lower number. Kafka calls these the **controller epoch** and **leader epoch** |
| **Leader steps down on its own** | If the leader can't reach a majority for a while, it **stops** acting as leader (Raft's CheckQuorum, or a lease it can't renew) |
| **Fencing tokens** | The **storage** itself rejects writes from an old leader, because they carry an older token (Concept 7). This catches the paused-leader case that nothing else can |
| **STONITH** ("shoot the other node in the head") | Before promoting a new primary, **forcibly power off** or isolate the old one (through the cloud API, the power supply, or by revoking its storage access) |
| **Route clients through one source of truth** | Apps find the leader through service discovery or a proxy that only points at the **current** leader, not a hard-coded address |
| **A safety margin on leases** | A new leader waits **longer than** the old lease plus maximum clock drift before acting |

#### The two-node problem

With only **two** nodes, a partition looks **exactly like** the other node dying. Each one has **1 of 2**, which isn't a majority. So either:

- both promote themselves (**split brain**), or
- neither does (**no failover at all**).

**The fix is a third voter**, often a small, cheap **witness** or **tiebreaker** in a different zone:

```
Zone A: [DB node 1]       Zone B: [DB node 2]       Zone C: [witness]
                    any 2 of 3 = majority → only one side can win
```

| Real system | How it avoids split brain |
|---|---|
| **PostgreSQL + Patroni** | Leader key in **etcd** (Raft) with a TTL. A primary that can't renew the key **demotes itself** |
| **MySQL Group Replication / InnoDB Cluster** | Built-in Paxos-based group membership with majority |
| **Redis Sentinel** | Failover needs a **quorum of sentinels** (run at least 3). `min-replicas-to-write` makes an isolated primary **stop accepting writes**, which limits lost data |
| **Kafka** | KRaft (Raft) for the controller. **Leader epochs** on every partition, so old leaders are rejected |
| **Elasticsearch** | A voting configuration with a majority of master-eligible nodes. Older versions needed `minimum_master_nodes` set by hand, and a wrong value caused many split brains |
| **Cloud managed databases** (RDS Multi-AZ, Cloud SQL) | The provider handles fencing and the DNS switch for you |

### Putting it together: the practice question

**"Why might two nodes both think they're the leader, and how do you prevent damage?"**

**Why:**

- A **partition** hides the old leader from the rest, so the majority elects a new one, while the old one still sees itself as leader.
- A **pause** (GC or VM) stops the old leader from renewing its lease. It wakes up after a new leader is chosen and doesn't know time has passed.
- **Clock drift** makes the old leader believe its lease is still valid.

Each node is acting **correctly on what it can see**. You can't fully stop a node from **believing** it's the leader.

**How to prevent damage:**

1. **Elect by majority** (Raft, etcd, ZooKeeper), so only one side can elect a leader, and use **3 or 5 voters**, never 2.
2. **Number every leadership period** (terms or epochs), and have everyone reject the lower number.
3. **Make the old leader step down** when it can't reach a majority or renew its lease.
4. **Fence at the resource:** every write carries the epoch or token, and the database or storage **rejects** stale ones. This is the only defence that works even when the old leader doesn't realise it's old.
5. For database failover, **STONITH**: cut off the old primary before promoting the new one.

### Before/after: how an answer sounds

**Before**

> "We'll run two scheduler instances. If the primary goes down, the secondary takes over."

The interviewer will ask, "How does the secondary know the primary is really down, and not just unreachable?"

**After**

> "Only one scheduler may run jobs, so instances elect a leader through an etcd lease, which is backed by Raft, so only a majority side can grant it. The leader renews the lease every few seconds and stops scheduling if it can't renew. But a long GC pause could still leave the old leader running jobs after the lease expires, so each leadership comes with an increasing fencing token from etcd, and every job write to the database includes it. The database rejects any write whose token is lower than the highest it has seen. Jobs are also idempotent, keyed by job ID and run date, so even if two instances overlap, the second run does nothing harmful. For the database itself, I'd use Patroni with a 3-node etcd cluster rather than a two-node setup, so there's always a tiebreaker."

### Remember this

- **Split brain** = two nodes acting as leader at once. It causes **diverged data, lost writes, and duplicate side effects**.
- Causes: **partitions, pauses, clock drift, asymmetric networks, two-node clusters, and human error**.
- You can't stop a node from **believing** it's the leader. You can stop its actions from **doing damage**.
- Elect through **majority-based** systems (Raft, etcd, ZooKeeper, Consul). Never rely on **two nodes** alone: add a **witness**.
- Give each leadership an **epoch or term**, and reject lower numbers everywhere.
- The old leader should **step down** when it loses contact with the majority.
- **Fencing at the storage** is the final safety net. **STONITH** cuts off an old database primary.
- Make the leader's work **idempotent**, so any overlap is harmless.

### Quick self-check

A company runs a primary and a standby database in two data centres. A monitoring script promotes the standby if it can't ping the primary for 30 seconds. One day, the link between the data centres fails for 2 minutes, and afterwards they find that some orders exist in one database but not the other. What happened, and how would you redesign it?

*(Answer: **Split brain.** The link failure made the primary **look** dead to the script, so it **promoted the standby**, while the primary was still alive and still serving app servers in its own data centre. Both accepted writes, so the data **diverged**. Redesign: use a **majority-based** failover manager (such as Patroni with a **3-node etcd** cluster, with the third node in a **third location** as a tiebreaker), so a promotion only happens on the side that has a majority. Have the isolated primary **demote itself** when it loses the leader key, **fence** it (STONITH, or revoke its network or storage access) before promoting, and route apps through a proxy or DNS that points only to the current primary.)*

## Concept 5: Quorum Reads and Writes (R + W > N)

### The idea in one line

In a database with **N copies** of each piece of data and **no single leader**, you write to **W** copies and read from **R** copies. If **R + W > N**, the copies you read **must overlap** with the copies you wrote, so a read always sees **at least one** copy with the latest value.

### Simple example: three notebooks

You keep a phone number in **3 notebooks** (N = 3), at home, at work, and in your bag.

- When the number changes, you're busy, so you only update **2 of them** (W = 2).
- When you need the number, you check **2 notebooks** (R = 2) and use the **newer** entry.

Can you ever get the old number? No. You updated 2 of the 3, and you look at 2 of the 3. Two groups of 2 picked from 3 notebooks **must share at least one notebook**, and that one has the new number.

But if you only updated **1** notebook (W = 1) and only checked **1** (R = 1), you could easily pick the one you didn't update. Then 1 + 1 = 2, which is **not** more than 3.

### Where this is used

Day 5 introduced **leaderless replication**: any replica can accept reads and writes, with no single primary. Databases in the **Dynamo family** work this way:

| Database | Notes |
|---|---|
| **Apache Cassandra** | Tunable consistency per query (`ONE`, `QUORUM`, `ALL`, and more) |
| **ScyllaDB** | Cassandra-compatible, same model |
| **Riak** | The classic Dynamo-style store, with vector clocks |
| **Amazon's original Dynamo** | The 2007 paper that started it. (DynamoDB, the AWS service, works differently inside) |

Raft (Concept 3) also uses quorums, but **always a majority, with a leader**. Here the quorum sizes are **tunable** and there's **no leader**.

### Why R + W > N works

```
N = 3 replicas: [R1] [R2] [R3]

Write x = 9 with W = 2:   [R1: 9] [R2: 9] [R3: 8 (old)]
Read with R = 2:          could pick {R1, R2}, {R1, R3}, or {R2, R3}
                          every pair includes R1 or R2 → sees 9 ✓
                          (with versions, the reader knows 9 is newer than 8)
```

**R + W > N means the read set and the write set must overlap in at least one replica.** That's the same "majorities overlap" idea as Raft, made tunable.

The reader gets several answers back, so each value carries a **version** (a timestamp, or a version vector from Concept 2). The reader keeps the **newest**.

### Choosing R and W for N = 3 (today's practice task)

| W | R | R + W > 3? | Writes survive | Reads survive | Good for |
|---|---|---|---|---|---|
| 1 | 1 | **No** (2) | 2 nodes down | 2 nodes down | **Fastest**, but reads can be **stale**. Caches, metrics |
| **2** | **2** | **Yes** (4) | 1 node down | 1 node down | **Balanced**. The usual default (`QUORUM`) |
| **3** | **1** | **Yes** (4) | **0** nodes down | 2 nodes down | **Read-heavy**: reads hit only one node |
| **1** | **3** | **Yes** (4) | 2 nodes down | **0** nodes down | **Write-heavy**: writes hit only one node |
| 3 | 3 | Yes (6) | 0 | 0 | Rarely sensible: slow and fragile |

#### Read-heavy system (for example a product catalogue)

- **R = 1, W = 3.** Every read asks just **one** replica, which is the fastest possible read, and it's still guaranteed fresh because **all 3** have every write.
- **Cost:** a write **fails if any one replica is down**. Write availability drops.
- **A common compromise:** **R = 2, W = 2** if you can't accept writes failing whenever one node is down. Reads are a bit slower, but both reads and writes survive one failure.

#### Write-heavy system (for example event logging, sensor data)

- **W = 1, R = 3.** Every write goes to just **one** replica, the fastest possible write. Reads must ask **all 3** to be sure of finding it.
- **Cost:** a read **fails if any one replica is down**.
- **A common compromise:** for many write-heavy workloads (metrics, logs), **slightly stale reads are fine**, so teams use **W = 1, R = 1** and accept eventual consistency.

**The trade-off in one sentence:** making one side **faster and more available** (smaller number) makes the other side **slower and less available** (bigger number), as long as you keep R + W > N.

### Choosing N

| N | Typical use |
|---|---|
| **3** | The usual default: survives one failure with QUORUM reads and writes |
| **5** | More fault tolerance, or more read capacity, at higher storage cost |
| **3 per data centre** | Multi-region setups (below) |

### How the copies catch up

With W < N, some replicas **miss** writes (they were down or slow). Three mechanisms bring them back in line:

| Mechanism | How it works | When |
|---|---|---|
| **Read repair** | When a read sees replicas with **different versions**, it writes the newest value back to the stale ones | During reads. Only fixes data that gets **read** |
| **Hinted handoff** | If a replica is down during a write, another node keeps a **hint** ("this belongs to R3") and hands it over when R3 comes back | During short outages |
| **Anti-entropy repair** | A background process compares replicas using **Merkle trees** (hashes of data ranges), and copies over only the ranges that differ | Regularly (for example `nodetool repair` in Cassandra). Catches everything else |

**Merkle trees, briefly:** each replica builds a tree of hashes: leaves are hashes of small key ranges, and parents are hashes of their children. Two replicas compare the **root** hash first. If it matches, they're identical. If not, they walk down only the branches that differ. This finds the few differing keys among millions **without sending all the data**.

### When R + W > N still isn't enough

Quorums give a strong **overlap** guarantee, but not the same thing as Raft's strict "everyone sees one order" (**linearizability**). These edge cases break it:

| Edge case | What goes wrong |
|---|---|
| **Sloppy quorum** | If the "home" replicas are down, writes go to **other** nodes temporarily (with hinted handoff). Now the read and write sets may **not overlap** |
| **A write that partly fails** | A write reaches 1 replica but not the 2 needed, so the client is told "**failed**." But that 1 replica keeps the value, and a later read may **see it**. The "failed" write appears anyway |
| **Concurrent writes** | Two clients write the same key at once. With **last write wins** and skewed clocks, one write is **silently lost** (Concepts 1 and 2) |
| **Read during a write** | A read can see the new value on one replica and the old one on another. Two readers at the same moment can see **different answers** |
| **A replica restored from an old backup** | It can carry old data that "looks" valid, and can reduce the number of up-to-date copies below W |

**What to say in an interview:** "R + W > N gives me read-after-write in the normal case, but it's not linearizable. For things like account balances or unique usernames I'd use a leader-based, consensus-backed store, or Cassandra's lightweight transactions, which use Paxos under the hood."

### Quorums across data centres

With replicas in several regions, a plain QUORUM would make every request **wait for another region**. Cassandra offers region-aware levels:

| Level | Waits for | Use when |
|---|---|---|
| `ONE` | Any one replica | Speed matters most, and staleness is fine |
| `LOCAL_QUORUM` | A majority **in the local data centre** | **The common default for multi-region.** Fast, and consistent within the region |
| `QUORUM` | A majority of **all** replicas across all regions | You need cross-region consistency and can accept the latency |
| `EACH_QUORUM` (writes) | A majority **in every** data centre | Strong cross-region writes. Slow, and fails if any region is down |
| `ALL` | Every replica | Almost never. Any single node down makes it fail |

In Java, the consistency level is set **per query**:

```
// DataStax Java driver
SimpleStatement read = SimpleStatement
    .newInstance("SELECT price FROM products WHERE id = ?", productId)
    .setConsistencyLevel(DefaultConsistencyLevel.LOCAL_QUORUM);

SimpleStatement write = SimpleStatement
    .newInstance("UPDATE products SET price = ? WHERE id = ?", price, productId)
    .setConsistencyLevel(DefaultConsistencyLevel.LOCAL_QUORUM);
```

LOCAL_QUORUM for both reads and writes (with 3 replicas per data centre: 2 + 2 > 3) gives **read-your-writes inside one region**, while other regions catch up asynchronously.

### Quorums in Raft vs in Dynamo-style stores

|   | Raft (leader-based) | Dynamo-style (leaderless) |
|---|---|---|
| Who accepts writes | **Only the leader** | **Any** replica (the coordinator for that request) |
| Quorum size | Always a **majority** | **Tunable** R and W |
| Order of writes | **One agreed order** (the log) | **No global order**. Conflicts resolved by timestamp or version vector |
| Consistency | **Linearizable** (with safe reads) | Overlap guarantee, **not linearizable** |
| During a partition | Minority side **can't write** | Both sides may keep writing (with sloppy quorums), then reconcile |
| Leader failover | Needs an election (a short pause) | **No leader**, so no failover pause |
| Best for | Metadata, coordination, balances | **High write volume**, high availability, data that tolerates some conflict |

### Before/after: how an answer sounds

**Before**

> "We'll use Cassandra with a replication factor of 3, so it's consistent."

The interviewer will ask, "Consistent at what read and write levels?"

**After**

> "With 3 replicas per region, I'd read and write at LOCAL_QUORUM: 2 + 2 is greater than 3, so a read in the same region always overlaps the latest write, and both reads and writes survive one node failing. For the product catalogue, which is very read-heavy, I could read at ONE and write at ALL for faster reads, but then any single node down would block writes, so I'd stick with LOCAL_QUORUM. Read repair, hinted handoff and scheduled anti-entropy repairs keep replicas in sync. I'd be clear that this isn't linearizable: concurrent writes use last-write-wins, so anything that can't lose an update, like inventory counts, would use lightweight transactions or a different, leader-based store."

### Remember this

- **N** replicas, write to **W**, read from **R**. If **R + W > N**, reads and writes **overlap**, so a read sees the latest write.
- Each value carries a **version**. The reader keeps the newest.
- For N = 3: **W = 2, R = 2** is balanced. **R = 1, W = 3** suits read-heavy. **W = 1, R = 3** suits write-heavy. Each choice trades **availability** between reads and writes.
- **Read repair, hinted handoff, and anti-entropy (Merkle trees)** bring stale replicas up to date.
- Quorums are **not linearizable**: sloppy quorums, partial write failures, concurrent writes, and LWW can still surprise you.
- Multi-region: **LOCAL_QUORUM** is the usual default.
- **Raft quorums** = majority + leader + one order. **Dynamo quorums** = tunable, leaderless, conflicts resolved later.

### Quick self-check

A Cassandra cluster has N = 3. The team writes at `ONE` and reads at `ONE` for speed. Users complain that after updating their profile, the page sometimes shows the **old** details. Explain why, and give two different fixes with their trade-offs.

*(Answer: With **W = 1 and R = 1**, R + W = 2, which is **not greater than 3**, so the replica a read hits may **not** be the one that took the write. Fix 1: use **LOCAL_QUORUM for both** (2 + 2 > 3): reads always overlap the latest write, and both still survive one node down, at the cost of **slightly higher latency**. Fix 2: keep writes at ONE but read at **ALL** (1 + 3 > 3): fresh reads, but **any single node down makes reads fail**. A third option is application-level **read-your-writes**: after an update, return the new profile from the write response, or route that user's next read with a higher consistency level.)*

## Concept 6: Gossip Protocols and Failure Detection

### The idea in one line

In a large cluster, nodes learn who's in the cluster and who's alive by **chatting with a few random neighbours every second** (**gossip**), so news spreads to everyone quickly with no central server. **Failure detectors** then decide when a quiet node should be treated as **dead**.

### Simple example: news spreading in an office

At 9 a.m. one person in a 1,000-person office hears that the canteen is closed. Every few minutes, each person who knows **tells two random colleagues**.

- After the first round, **3** people know. Then about **9**, then about **27**...
- The number of people who know roughly **triples every round**.
- In about **7 rounds**, everyone knows, and nobody had to send an email to all 1,000 people.

It also **survives problems**: if a few people are on leave or don't pass it on, the news still reaches everyone through other paths.

That's gossip. The people are **nodes**, the news is **cluster state** (who's alive, who owns which data), and each "round" is about **one second**.

### Why not just use a central heartbeat server?

| Approach | Problem |
|---|---|
| **Every node pings one central monitor** | The monitor is a **single point of failure** and a **bottleneck** for thousands of nodes |
| **Every node pings every other node** | With N nodes, that's about **N² messages**: 1,000 nodes means ~1,000,000 pings per round |
| **Gossip** | Each node talks to only a **few** random peers per round. Load per node stays **constant**, and information still reaches everyone in about **log(N)** rounds |

| Cluster size | Rounds for news to reach everyone (roughly) |
|---|---|
| 10 nodes | ~3 to 4 |
| 100 nodes | ~5 to 7 |
| 1,000 nodes | ~7 to 10 |
| 10,000 nodes | ~9 to 14 |

Growing the cluster **10x** adds only **a few** rounds. That's why gossip scales so well.

### How gossip works

Every node keeps a **membership table**: what it knows about every other node, each entry with a **version** (often a heartbeat counter that the node itself increases).

```
Every second, on every node:
  1. Increase MY OWN heartbeat counter
  2. Pick 1-3 random peers
  3. Send them my membership table (or a summary of it)
  4. For each node in the table I receive:
        keep whichever entry has the HIGHER version
```

```
Node A's table             Node B's table              After A and B gossip
A: heartbeat 120           A: heartbeat 117            A: 120   (A's is newer)
B: heartbeat  88           B: heartbeat  91            B:  91   (B's is newer)
C: heartbeat  45 (alive)   C: heartbeat  52 (alive)    C:  52
D: heartbeat  30           D: (not known yet)          D:  30   (B learns about D)
```

Because entries are merged by **"higher version wins,"** the order of gossip doesn't matter, and every node **converges** to the same picture.

#### What gets gossiped

| Information | Example |
|---|---|
| **Membership** | Which nodes exist, and which joined or left |
| **Liveness** | Each node's heartbeat counter, and suspected or dead status |
| **Data ownership** | Cassandra gossips which **token ranges** each node owns (Day 5's consistent hashing ring) |
| **Load and health** | CPU, disk use, and how far behind a node is |
| **Schema or config versions** | So nodes notice that they disagree, and fetch the latest |

### Failure detection: when is a node "dead"?

From Concept 1: you **can't know** a node is dead. You can only notice it's been **quiet**. A failure detector turns "quiet for a while" into a decision.

#### Approach 1: fixed timeout

"If I haven't seen node C's heartbeat counter go up for **10 seconds**, C is dead."

Simple, but it has the problem from Concept 1: **too short** gives false alarms during GC pauses and network blips, **too long** makes real failures slow to notice. And one fixed number can't suit both a quiet LAN and a busy cross-region link.

#### Approach 2: phi accrual failure detector

Instead of a yes/no answer, it gives a **suspicion level** (phi, written φ) that **rises the longer a node stays quiet**, based on how regular that node's heartbeats **normally** are.

```
Node C usually sends a heartbeat every ~1.0 s (it rarely varies)

Time since last heartbeat:   0.5 s    1.0 s    2.0 s    4.0 s    8.0 s
Suspicion (phi):              0.1      0.5      3        8       16+
                                               ↑         ↑
                                       "a bit late"   above threshold → treat as down
```

| Feature | Why it helps |
|---|---|
| **Learns each node's normal pattern** | A node with jittery heartbeats gets more slack. A very regular one is suspected sooner |
| **A tunable threshold** | Cassandra's `phi_convict_threshold` (default 8). Raise it on noisy networks such as cloud or cross-region |
| **Adapts automatically** | As the network gets slower or faster, the detector adjusts |

Used by **Cassandra** and **Akka Cluster**.

#### Approach 3: SWIM (probe, then ask others to check)

**SWIM** (Scalable Weakly-consistent Infection-style Membership) is used by **HashiCorp's memberlist** library, which **Consul** and **Serf** are built on.

```
Every round, node A picks a random node C:

1. A ──ping──→ C                     C answers? → C is alive. Done.
2. No answer in time?
   A asks k other nodes (say B, D, E): "please ping C for me"   (indirect probe)
   B ──ping──→ C, D ──ping──→ C ...
   Any of them gets an answer?  → C is alive (A's own link to C was the problem)
3. Still nothing → mark C as SUSPECT, and gossip that
4. C (if alive) hears it's suspected → gossips "I'm alive" with a higher
   incarnation number, which cancels the suspicion
5. No refutation within the suspicion timeout → C is DEAD, gossip that
```

| SWIM feature | What it prevents |
|---|---|
| **Indirect probes** through other nodes | Declaring C dead just because the **link between A and C** is bad |
| **A suspect stage** before dead | Removing a node during a **short** pause |
| **Incarnation numbers** | A healthy node being stuck as "suspect." It can **disprove** the rumour with a higher number |
| **Spreading updates by gossip** | Constant load per node, even in very large clusters |

#### Comparing the approaches

|   | Fixed timeout | Phi accrual | SWIM |
|---|---|---|---|
| Adapts to network conditions | **No** | **Yes** | Partly (suspicion timeouts) |
| Handles a bad link between two nodes | **No** | **No** | **Yes** (indirect probes) |
| Complexity | **Lowest** | Medium | Medium |
| Used by | Simple systems, Kubernetes probes | Cassandra, Akka | Consul, Serf, Nomad |

#### The two qualities every failure detector trades off

| Quality | Meaning | Improved by |
|---|---|---|
| **Completeness and speed** | A dead node is noticed, and **quickly** | Shorter timeouts, lower thresholds |
| **Accuracy** | A **live** node isn't wrongly declared dead | Longer timeouts, higher thresholds, indirect probes |

You can't max out both. Choose based on what a **false alarm costs**. If declaring a node dead triggers a **heavy rebalance** (moving terabytes of data), lean towards **accuracy**. If it only removes the node from a load balancer for a few seconds, lean towards **speed**.

### Gossip is eventually consistent, and that's a limit

Gossip means **every node eventually** has the same view, but at any moment, **two nodes may disagree** about who's alive. That's fine for:

- **Routing hints** ("send requests for this key to node C")
- **Membership and health** used by a load balancer
- **Spreading** information that's already been decided elsewhere

It's **not** enough for decisions that must be **agreed exactly once**:

- Who is the **leader**?
- Who **holds the lock**?
- Which node **owns** this shard right now, if two owners would corrupt data?

For those, use **consensus** (Raft, Concept 3). **Consul** is a good example of using **both**: **gossip (Serf)** for membership and health across thousands of nodes, and **Raft** among 3 or 5 servers for the service catalogue and key-value store.

### Where gossip is used

| System | What gossip does there |
|---|---|
| **Cassandra / ScyllaDB** | Membership, liveness (phi accrual), token ownership, schema versions |
| **Consul / Serf / Nomad** | Membership and failure detection (SWIM), plus broadcasting events |
| **Redis Cluster** | The **cluster bus**: nodes gossip slot ownership and failure reports. A majority of primaries must agree before a replica is promoted |
| **Akka Cluster** | Membership and failure detection (phi accrual) |
| **Amazon's original Dynamo** | Membership and ring ownership |
| **Blockchains (Bitcoin, Ethereum)** | Spreading transactions and blocks between peers |

### Before/after: how an answer sounds

**Before**

> "Each node sends a heartbeat to a monitoring server, and if it misses three, we remove it."

The interviewer will ask, "What happens with 5,000 nodes, or if the monitoring server is down, or if one link is just slow?"

**After**

> "For membership across thousands of nodes, I'd use gossip: every second each node exchanges its membership table with a few random peers, so updates reach everyone in about log N rounds with constant load per node and no central point of failure. For failure detection, I'd use SWIM-style probing, as in Consul's memberlist: if a direct ping fails, ask a few other nodes to probe indirectly, then mark the node suspect and only declare it dead if it doesn't refute that within a timeout. That avoids removing healthy nodes because of one bad link or a GC pause. Gossip is eventually consistent, so anything that must be agreed exactly once, like leadership or shard ownership, goes through a small Raft group instead."

### Remember this

- **Gossip:** every round, each node swaps state with **a few random peers**. News reaches everyone in **~log(N) rounds**, with **constant load per node** and **no central server**.
- Merge rule: **higher version wins**, so all nodes **converge**.
- Gossip carries **membership, liveness, data ownership, load, and versions**.
- **Failure detectors** turn "quiet for a while" into "dead":
    - **Fixed timeout:** simple, but brittle.
    - **Phi accrual:** a suspicion level that **adapts** to each node (Cassandra, Akka).
    - **SWIM:** direct ping, **indirect probes**, a **suspect** stage, and **incarnation numbers** (Consul).
- Every detector trades **speed** against **accuracy**. Choose by what a false alarm costs.
- Gossip is **eventually consistent**. Use **Raft** for decisions that must be agreed exactly once.

### Quick self-check

A 2,000-node Cassandra cluster runs in the cloud. Every few days, a healthy node is marked down for a few seconds during a burst of network jitter, which triggers unnecessary hinted handoffs and alerts. What would you change, and what's the cost of that change?

*(Answer: The **phi accrual** detector is too **sensitive** for this network. Raise `phi_convict_threshold` (for example from 8 to **10 or 12**, a common recommendation for cloud environments), so a node must be quiet for **longer, relative to its normal pattern**, before it's convicted. The **cost** is that a **really** dead node is detected **more slowly**, so requests to it time out for a bit longer before traffic moves away. Also check what's causing the jitter, such as **GC pauses** on the nodes (Day 19) or an overloaded network, since fixing the cause beats hiding it.)*

## Concept 7: Fencing Tokens and Why Distributed Locks Are Tricky

### The idea in one line

A distributed lock **with an expiry can't guarantee** that only one process holds it, because a holder can be **paused or delayed** past the expiry without knowing. The fix is a **fencing token**: an **increasing number** handed out with every lock, which the **storage checks**, rejecting any write that carries an **older** number.

### Simple example: hotel key cards

You check into room 214 and get a key card. You check out, but **keep the card** in your pocket by mistake. That afternoon, a new guest checks into room 214.

What stops you walking back in with your old card? Not your **honesty**, and not your **memory**. It's the **door lock**: when the new guest's card was first used, it **reprogrammed** the lock, and now the lock **rejects every older card**.

- The hotel doesn't need to **chase you down** and take your card.
- It doesn't matter **when** you try, or whether you **believe** you're still a guest.
- The **lock itself** knows which card is the newest.

That's fencing. The key card is the **fencing token**. The door lock is the **storage** that checks it. You, wandering back with an old card, are the **paused process** that still thinks it holds the lock.

### Why we use distributed locks

| Use | Example |
|---|---|
| **Run a job once** | Only one instance runs tonight's invoice generation |
| **Protect a shared resource** | Only one worker writes to a file or a third-party account at a time |
| **Leader work** | The elected leader (Concept 4) holds a lock while it does leader-only work |
| **Avoid duplicate processing** | Only one worker processes order 1001's refund |

#### Two very different reasons to lock

This distinction, made popular by Martin Kleppmann, decides how careful you need to be:

|   | Lock for efficiency | Lock for correctness |
|---|---|---|
| Purpose | Avoid **wasted work** | Avoid **wrong results** |
| If two processes hold it at once | Some work is done **twice**. Annoying, but harmless | **Data is corrupted**, money is lost, a seat is sold twice |
| Example | Two instances both rebuild the same cache, or both send a daily report | Two instances both debit the same account, or both write a file and one overwrites the other |
| What's good enough | A **simple Redis lock** | A lock **plus fencing tokens**, or no lock at all (use the database's own guarantees) |

**Always ask: "What happens if two holders overlap?"** The answer tells you which column you're in.

### The basic Redis lock

```
# Acquire: set only if not set (NX), expire after 30 s (PX)
SET lock:invoice-job  <unique-owner-id>  NX  PX 30000
   → "OK"  = I hold the lock
   → nil   = someone else holds it

# Release: delete ONLY if I'm still the owner (atomic, so use a Lua script)
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

| Detail | Why |
|---|---|
| **NX** | Only one client can set the key |
| **PX (expiry)** | If the holder crashes, the lock **frees itself**. Without this, a crash would block everyone forever |
| **Unique owner value** (a UUID) | So you never release **someone else's** lock |
| **Compare-and-delete in Lua** | "Check owner, then delete" must be **atomic**, or the lock could expire and change hands between the two steps |

In Java, **Redisson** wraps all of this (`RLock`), including a **watchdog** that keeps extending the expiry while the holder is alive.

### Where it breaks

The expiry that **saves you from crashes** is exactly what **creates two holders**.

#### Break 1: a pause (the classic)

```
Client 1                         Redis                     Storage
acquire lock (30 s) ───────────→ OK
starts work
    ── 40-second GC pause ──
                                 lock EXPIRES at 30 s
                    Client 2 ──→ acquire → OK
                                 Client 2 writes ──────────→ file v2 ✓
Client 1 wakes up, still "holds" the lock (as far as it knows)
Client 1 writes ───────────────────────────────────────────→ file v1  ✗ overwrites v2!
```

Client 1 did nothing wrong in its own code. It **checked** that it had the lock. The pause happened **after** the check. (A watchdog that extends the lock doesn't help either: it was paused too.)

#### Break 2: network delay

The same thing can happen with **no pause at all**: Client 1 sends its write while it holds the lock, but the packet is **delayed** in the network and arrives at the storage **after** the lock has expired and Client 2 has written.

#### Break 3: Redis failover

```
Client 1 acquires the lock on the Redis primary.
The primary crashes BEFORE replicating the key to its replica (replication is async).
The replica is promoted. It has no lock key.
Client 2 acquires the "same" lock → two holders.
```

#### Break 4: clock jumps

The expiry is measured by the **Redis server's clock**. If that clock **jumps forward** (Concept 1), the lock expires early.

### Redlock, and why it's debated

**Redlock** is an algorithm by Redis's creator: acquire the lock on a **majority of 5 independent Redis servers** within a time limit. It fixes **Break 3** (one server failing).

But it **still** relies on **timing**: it assumes pauses, network delays, and clock drift are **small** compared with the lock's expiry. It doesn't fix **Breaks 1 and 2**, and it gives **no fencing token**. Kleppmann's well-known critique argues that for **correctness**, that's not good enough. Redis's creator argued that the timing assumptions are reasonable in practice.

**What to say in an interview:** "Redlock is fine for **efficiency** locks. For **correctness**, I wouldn't rely on any lock with an expiry on its own. I'd add **fencing tokens**, or avoid the lock and use the database's guarantees."

### Fencing tokens: the fix

**How it works:**

1. Every time the lock service **grants** the lock, it also returns a **token**: a number that is **higher** than any token it has given before.
2. The holder **sends the token with every write** to the storage.
3. The storage **remembers the highest token it has accepted**, and **rejects** any write with a **lower** token.

```
Client 1                         Lock service              Storage (highest seen: 33)
acquire ───────────────────────→ OK, token 34
    ── long GC pause ──
                                 lock expires
                    Client 2 ──→ acquire → OK, token 35
                                 Client 2 writes (token 35) ──→ 35 > 34 ✓ accepted
                                                               (highest seen: 35)
Client 1 wakes up, writes (token 34) ─────────────────────────→ 34 < 35 ✗ REJECTED
```

The old holder **still thinks** it holds the lock, and that doesn't matter. Like the hotel door, the **storage** decides. This is the same idea as Raft's **terms** and Kafka's **leader epochs** (Concept 4): a newer number always beats an older one.

#### Where the token comes from

| Lock service | Token |
|---|---|
| **etcd** | The key's **revision** number (it increases with every change in the cluster) |
| **ZooKeeper** | The node's **zxid** (transaction ID), or the **sequence number** of the lock node |
| **A database** | A **sequence**, or an increasing version on the lock row |
| **Redis** | **No built-in token.** You'd need to generate one yourself (for example `INCR`), which brings back the failover problem |

#### Checking the token in the storage

If the storage is **your own database**, the check is one condition on the write:

```
-- The resource row remembers the highest token that has written to it
UPDATE invoice_runs
   SET status = 'DONE', output_file = :file, fence_token = :token
 WHERE run_date = :date
   AND fence_token < :token;        -- an older holder's write updates 0 rows

-- 0 rows updated → we've been fenced off: stop, log it, don't retry
```

```
long token = lock.acquire("invoice-job");        // e.g. the etcd revision
try {
    Result r = generateInvoices();
    int updated = repo.completeRun(today, r, token);
    if (updated == 0) {
        log.warn("Fenced off: a newer lock holder has already written");
    }
} finally {
    lock.release("invoice-job");
}
```

#### The catch: the storage must help

Fencing only works if the **resource checks the token**. Your database can. But many resources **can't**:

| Resource | Can it check a token? | What to do instead |
|---|---|---|
| **Your own database** | **Yes** (a condition in the write) | Use fencing |
| **Object storage** (S3) | Partly. **Conditional writes** (only write if the object's version or ETag matches) give a similar check | Use conditional writes |
| **A third-party API** (payment provider, email service) | **No** | Use **idempotency keys** (Day 2), so a duplicate call has no extra effect |
| **A local file on a shared disk** | **No** | Use a resource that can check, or redesign |

### Often, the best lock is no lock

Before adding a distributed lock, ask whether the **database or the architecture** can guarantee the same thing more simply:

| Instead of a distributed lock... | Use | Why it's safer |
|---|---|---|
| Locking before updating a row | **`SELECT ... FOR UPDATE`** or an **atomic update** (`UPDATE ... WHERE stock > 0`) | The database is the **single source of truth**, and its locks don't expire mid-operation |
| Locking to stop lost updates | **Optimistic concurrency**: a **version column** (Day 20) | The version check **is** a fencing token, built into the write |
| Locking so only one worker handles each order | **Partition by key** (a Kafka partition per order ID, Day 8) | One consumer per partition means **one writer per key** by design |
| Locking so a job runs once | **Idempotent job + unique constraint** on (job, date) | Even if two runs overlap, only one can insert the "done" row |
| A lock for leader-only work | **Leader election with epochs + fencing** (Concept 4) | Epochs reject the old leader's writes |
| A lock for scheduled jobs (efficiency only) | **ShedLock** (stores the lock in your database) | Simple, and good enough when an occasional overlap is harmless |

### Choosing a lock

| Need | Choice |
|---|---|
| **Efficiency**: overlap is just wasted work | Redis lock (`SET NX PX`) or ShedLock |
| **Correctness**, and the resource is your database | **Database transactions or atomic updates**. Add fencing if you also hold an external lock |
| **Correctness** across services, with a resource that can check tokens | **etcd or ZooKeeper lock + fencing tokens** |
| **Correctness**, and the resource can't check tokens (a third-party API) | **Idempotency keys** at that API, plus reconciliation |

#### Lock hygiene, whatever you choose

- Set the **expiry longer** than the longest normal operation, with margin.
- **Renew** the lock while working (a watchdog), and **check** you still hold it before each important step, knowing that a check alone **isn't** a guarantee.
- Use a **unique owner ID**, and only release a lock you own.
- Set a **timeout on acquiring** the lock, so callers don't wait forever.
- **Log and alert** when a write is fenced off: it means a pause or delay happened, and that's worth investigating.

### Before/after: how an answer sounds

**Before**

> "We'll use a Redis lock so that only one instance processes refunds."

The interviewer will ask, "What if the lock expires while an instance is still processing?"

**After**

> "First I'd ask whether overlap is harmful. For refunds it is, because a double refund loses money, so a Redis lock with an expiry isn't enough on its own: a GC pause or network delay can leave the old holder writing after the lock has moved on, and Redis failover can lose the lock entirely. I'd avoid a separate lock and rely on the database: each refund row has a unique refund ID and a status, and the worker claims it with an atomic UPDATE ... WHERE status = 'PENDING', so only one worker can claim it. The call to the payment provider uses the refund ID as an idempotency key, so even a retried or duplicated call refunds once. If we did need a cross-service lock, I'd take it from etcd and pass its revision as a fencing token, which the database checks on every write."

### Remember this

- A lock **with an expiry** can have **two holders**: **pauses**, **network delays**, **Redis failover**, and **clock jumps** all cause it.
- **Checking** that you hold the lock doesn't help: the pause can happen **right after** the check.
- Ask first: is this lock for **efficiency** (overlap is wasted work) or **correctness** (overlap corrupts data)?
- **Redis** **`SET NX PX`** (with a unique owner and compare-and-delete) is fine for **efficiency**. **Redlock** is debated, and gives no fencing token.
- **Fencing token:** an **increasing number** per lock grant. The **storage rejects** writes with a lower token than it has already seen.
- Tokens come from **etcd revisions**, **ZooKeeper zxids**, or **database sequences**.
- Fencing needs the **resource to check**. If it can't, use **idempotency keys**.
- Often the best lock is **no lock**: **atomic updates, version columns, partitioning by key, unique constraints**.

### Quick self-check

A nightly job exports orders to a partner's SFTP server. Two instances run it, guarded by a Redis lock with a 5-minute expiry. One night, a 7-minute stop-the-world GC pause hits the first instance mid-export, and the partner receives a **corrupted file** that mixes two exports. Explain what happened, and why a fencing token alone wouldn't fix it.

*(Answer: The first instance took the lock and started writing, then **paused for 7 minutes**. The lock **expired after 5**, the second instance took it and started writing the **same file**, and when the first instance woke up it **carried on writing**, so the two exports were **interleaved**. A fencing token needs the **resource to check it**, and a plain **SFTP server can't**. Better fixes: have each instance write to a **unique temporary file** (for example named with the run ID) and then do an **atomic rename** to the final name, so a half-written or overlapping file is never seen. Also record the export in a **database row with a unique constraint on the date**, so only one run can be marked as the official export, and tune the JVM (Day 19) so 7-minute pauses don't happen.)*

## Day 10 Wrap-up

### Day 10 is complete

You've covered all 7 concepts:

1. Why distributed systems are hard (partial failure, unreliable networks, timeouts, no shared clock, process pauses)
2. Time and ordering (happened-before, Lamport clocks, vector clocks, hybrid logical clocks, TrueTime)
3. Consensus with Raft (leader election, terms, log replication, commits, safe reads, multi-Raft)
4. Leader election and split brain (how it happens, epochs, witnesses, STONITH, fencing)
5. Quorum reads and writes (R + W > N, read repair, hinted handoff, Merkle trees, LOCAL_QUORUM)
6. Gossip protocols and failure detection (log N spreading, phi accrual, SWIM)
7. Fencing tokens and distributed locks (why expiring locks fail, Redlock, fencing, alternatives to locks)

### Practice for the rest of today (about 45 minutes)

- **Walk through a 5-node cluster where the leader dies.** Without looking at Concept 3, write the timeline:
    - What the followers notice, and when (heartbeats and randomised election timeouts)
    - Who becomes a candidate, what **term** it uses, and how many **votes** it needs
    - Why a node with an **older log** can't win
    - What happens to **uncommitted** entries the old leader had
    - What happens when the **old leader comes back**
    - What changes if, instead of crashing, the leader is cut off in a **2-node minority**
- **Given N = 3, choose R and W** for:
    - A **read-heavy** system (a product catalogue)
    - A **write-heavy** system (sensor readings)
    - For each, say how many node failures **reads** and **writes** can survive, and whether you'd accept **stale reads** instead
- Write your one-page notes, one line per concept.

### You're done with Day 10 when

You can explain why two nodes might both think they're the leader, and how to prevent damage.
