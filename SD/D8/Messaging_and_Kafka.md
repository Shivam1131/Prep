# System Design Study Notes

**Day 8: Messaging and Kafka**

## Syllabus for Day 8: Messaging and Kafka

Welcome to Week 2. Week 1 gave you the foundations. Week 2 covers the **building blocks that make systems reliable at scale**, starting with messaging.

Each day follows the same 2-hour split: 45 min learn, 45 min practice, 30 min notes.

### Topics

- Why use messaging: decoupling, buffering spikes, async work
- Queue vs log: RabbitMQ/SQS style vs Kafka style
- Kafka internals in plain English: topics, partitions, offsets, consumer groups, replication, leader and followers
- Delivery guarantees: at-most-once, at-least-once, exactly-once (and what it really means)
- Ordering: why it only holds within a partition, and how to choose a partition key
- Failure handling: retries, dead letter queues, poison messages
- Backpressure and consumer lag

### Practice

- Design an order-processing pipeline using Kafka. Choose the topic, partition key, and consumer group setup.
- Explain what happens when a consumer crashes halfway through processing a message.

### You're done when

You can explain why at-least-once delivery forces you to make consumers idempotent.

## Concept 1: Why Use Messaging

### The idea in one line

Instead of one service **calling** another and **waiting**, the first service **drops a message** into a middle layer (a **broker**), and other services pick it up **when they are ready**.

### Simple example: a restaurant

- **Without messaging:** the waiter walks into the kitchen, waits until the dish is cooked, then returns to the customer. One slow dish blocks the waiter.
- **With messaging:** the waiter pins an **order ticket** on the kitchen rail and goes back to serving. The kitchen takes tickets **at its own pace**.

The ticket rail is the **broker**. The tickets are **messages**.

### The problem: a synchronous chain

A customer places an order. The Order service calls everything else, one after another:

```
Customer → Order service
              ├─→ Payment service        (300 ms)
              ├─→ Inventory service      (100 ms)
              ├─→ Email service          (400 ms)
              ├─→ Analytics service      (150 ms)
              └─→ Loyalty points service (100 ms)

Total wait for the customer: about 1,050 ms
```

**What goes wrong**

| Problem | Example |
|---|---|
| **Slow** | The customer waits for the email and analytics, which they don't care about |
| **Fragile** | If the Email service is down, the whole order **fails** |
| **Tightly coupled** | The Order service must know about every other service. Adding a new one means changing the Order service |
| **Spikes crush everything** | A sale sends 10x traffic, and the slowest service (Email) becomes the bottleneck for all |
| **Hard to scale parts separately** | You can't give just the Email service more capacity without it affecting the caller |

### The fix: put a broker in the middle

```
Customer → Order service ──publishes──→ [ Broker ] ──→ Email service
                                              │──────→ Analytics service
                                              └──────→ Loyalty service
```

The Order service only does what **must** happen now (take payment, save the order), then **publishes an "OrderPlaced" message**, and replies. Everyone else reacts **later**.

```
Customer waits only for: payment (300 ms) + save the order (50 ms) + publish (5 ms)
Total: about 350 ms, instead of 1,050 ms
```

### The words you will hear

| Term | Meaning |
|---|---|
| **Message** | A small piece of data describing something that happened or something to do |
| **Producer** | The service that **sends** messages |
| **Broker** | The middle system that **stores and delivers** messages (Kafka, RabbitMQ, SQS) |
| **Consumer** | The service that **receives and processes** messages |
| **Queue or topic** | A named place in the broker where messages wait |

### The 3 big benefits

#### 1. Decoupling

Producer and consumers **don't know each other**. The Order service only knows "I publish OrderPlaced."

- **Add a new consumer** (a Fraud service) without touching the Order service.
- **Change or replace** the Email service without anyone noticing.
- Teams can **deploy and scale independently**.

#### 2. Buffering (absorbing spikes)

The broker **holds messages** until consumers catch up.

```
Normal:     100 orders per second   → consumers handle 100 per second
Flash sale: 2,000 orders per second → broker stores the extra; consumers keep
    working at 300 per second
            The backlog is cleared after the sale, and nothing was dropped
```

Without a broker, the extra traffic would hit the consumers directly and **crash them**. This idea is called **load leveling**.

#### 3. Async work (fast replies)

Slow, non-urgent work (emails, resizing an image, generating a PDF, updating search) happens **after** the user gets a reply.

**Before (synchronous):**

```
public OrderResponse placeOrder(Order order) {
    payment.charge(order);
    orderRepo.save(order);
    emailService.sendConfirmation(order);   // 400 ms, and can fail
    analytics.track(order);                 // 150 ms
    loyalty.addPoints(order);               // 100 ms
    return new OrderResponse(order.getId());
}
```

**After (asynchronous):**

```
public OrderResponse placeOrder(Order order) {
    payment.charge(order);
    orderRepo.save(order);
    kafka.send("order-events", order.getId(), new OrderPlaced(order));  // a few ms
    return new OrderResponse(order.getId());
}

// Elsewhere, each consumer reacts on its own:
@KafkaListener(topics = "order-events", groupId = "email-service")
public void onOrderPlaced(OrderPlaced event) {
    emailService.sendConfirmation(event);
}
```

### More benefits

| Benefit | What it means |
|---|---|
| **Fan-out** | One message can be delivered to **many** consumers (email, analytics, loyalty) |
| **Resilience** | If the Email service is down, messages **wait**, and are processed when it returns. The order still succeeds |
| **Retries** | A failed message can be **tried again** without the customer doing anything |
| **Independent scaling** | Add more consumer instances only for the slow service |
| **Smoothing** | Work is spread over time, so databases see steady load instead of bursts |
| **Audit and replay** | Some brokers (like Kafka) **keep** messages, so you can **replay** them later |

### What it costs (be honest about trade-offs)

| Cost | What it means |
|---|---|
| **Eventual consistency** | The email may arrive a few seconds after the order. Data in different services is briefly out of step |
| **A new system to run** | The broker needs setup, monitoring, backups, and scaling |
| **Duplicates are possible** | A message may be delivered **more than once**, so consumers must cope (we'll cover this later today) |
| **Ordering is limited** | Order is guaranteed only in certain cases |
| **Harder debugging** | A request now spans services and time. You need **trace IDs** and good logs |
| **No immediate answer** | The producer can't get a result back directly from a consumer |
| **Backlogs can grow** | If consumers are too slow, messages pile up (we'll cover lag later today) |

### Synchronous or asynchronous? How to choose

| Situation | Choice | Why |
|---|---|---|
| The caller **needs the answer now** (check a price, validate a coupon) | **Synchronous** (REST or gRPC) | A reply is required |
| Work is **slow and the user doesn't need to wait** (email, PDF, image resize) | **Asynchronous** | Faster reply |
| **Many services** must react to one event | **Asynchronous** (fan-out) | Decoupling |
| **Spiky traffic**, and consumers are slower than producers | **Asynchronous** | Buffering |
| The next service may be **down**, but work must still happen | **Asynchronous** | Resilience |
| You need **strong, immediate consistency** across steps (a money transfer) | Usually **synchronous or a Saga** (Week 2 later) | Fewer surprises |
| A simple app with 2 services and low traffic | **Probably synchronous** | Don't add a broker you don't need |

**Rule of thumb:** keep **the must-happen-now part** synchronous (payment, saving the order), and make **the react-later part** asynchronous (email, analytics, search, notifications).

### Two kinds of messages

| Type | Meaning | Example | Who decides what happens? |
|---|---|---|---|
| **Command** | "**Do this**" (addressed to one service) | `SendEmail`, `ChargeCard` | The sender |
| **Event** | "**This happened**" (a fact, for anyone interested) | `OrderPlaced`, `PaymentFailed` | Each consumer decides |

Events give **more decoupling**, because the producer doesn't tell anyone what to do. It just announces a fact.

### Before/after: how an answer sounds

**Before**

> "When an order is placed, the order service calls the email, inventory, and analytics services."

**After**

> "The order service does only the must-happen-now steps, which are payment and saving the order, then publishes an OrderPlaced event. Email, analytics, and loyalty consume it independently. This keeps the customer's response fast, and an email outage doesn't fail the order. It also lets the broker absorb a flash sale, and lets us add a fraud service later without touching the order service. The cost is eventual consistency and duplicate delivery, so consumers must be idempotent."

### Remember this

- **Messaging = producers publish, a broker stores, consumers process later.**
- Three big wins: **decoupling, buffering spikes, and async work**. Also **fan-out, resilience, and retries**.
- Costs: **eventual consistency, a new system to run, duplicates, limited ordering, harder debugging**.
- Keep **must-happen-now** work synchronous, and **react-later** work asynchronous.
- A **command** says "do this." An **event** says "this happened."

### Quick self-check

A "reset password" feature calls a slow email service that sometimes times out, and users complain the page hangs. How would messaging help?

*(Answer: The service saves the reset token, **publishes a "ResetRequested" message**, and replies right away. The email consumer sends the email **later**, with **retries** if the email service is slow or down, so the page no longer hangs and a temporary outage doesn't lose the email.)*

## Concept 2: Queue vs Log (RabbitMQ and SQS Style vs Kafka Style)

### The idea in one line

Brokers come in **two shapes**:

- A **queue** is a **to-do list**: a message is handed to one worker, and **disappears once it is done**.
- A **log** is a **diary**: every message is **written in order and kept**, and each reader keeps **their own bookmark**.

Knowing which shape you need is the most important messaging decision.

### Shape 1: The queue (RabbitMQ, SQS, ActiveMQ)

#### How it works

Messages wait in a line. Consumers **take** messages from the front. Once a consumer **acknowledges** (acks) a message, the broker **deletes** it.

```
Producer ──→ [ M5 | M4 | M3 | M2 | M1 ] ──→ Consumer A  (takes M1)
                                         ──→ Consumer B  (takes M2)
                                         ──→ Consumer C  (takes M3)

After an ack, the message is GONE.
```

#### The key behaviour: competing consumers

Several consumers read from the **same queue**, and **each message goes to only one of them**. This spreads the work.

```
10,000 emails to send, 5 workers on one queue → each worker handles about 2,000
```

#### Real example: SQS in Java

```
// Producer
sqs.sendMessage(SendMessageRequest.builder()
    .queueUrl(queueUrl)
    .messageBody(json)
    .build());

// Consumer
List<Message> msgs = sqs.receiveMessage(r ->
    r.queueUrl(queueUrl).maxNumberOfMessages(10)).messages();
for (Message m : msgs) {
    process(m);
    sqs.deleteMessage(d -> d.queueUrl(queueUrl).receiptHandle(m.receiptHandle()));
        // the "ack"
}
```

#### What happens if a consumer crashes mid-work?

- The message was **taken but not acknowledged**.
- After a **visibility timeout** (SQS) or when the connection drops (RabbitMQ), the broker **puts it back** in the queue for someone else.

```
Consumer A takes M1 → crashes before ack → broker re-queues M1 → Consumer B
    processes M1
```

#### Strengths and limits

| Strengths | Limits |
|---|---|
| **Simple mental model:** a to-do list | Messages are **deleted** after being processed, so **no replay** |
| Great **work distribution** (task queues) | **One message goes to one consumer.** To tell many services, you need extra setup (fan-out exchanges, or one queue per service) |
| **Per-message** features: delays, priorities, routing rules (RabbitMQ) | Throughput is lower than a log (in the tens of thousands per second per queue, typically) |
| Easy **retry and dead-letter** handling | Ordering is weak when several consumers compete |
| Managed options need little operations work (SQS) | Hard to **add a new consumer that needs past messages** |

#### Best for

**Task processing:** "do this job once." Sending emails, resizing images, generating reports, payment retries, background jobs.

### Shape 2: The log (Kafka, Pulsar, Kinesis, Redpanda)

#### How it works

Messages are **appended to the end of a log**, and **kept** (for hours, days, or forever). The log never removes a message when someone reads it. Each consumer has an **offset**, which is a **bookmark** saying "I have read up to here."

```
Log:     [ M0 | M1 | M2 | M3 | M4 | M5 | M6 | M7 ]
offset:    0    1    2    3    4    5    6    7

Email service bookmark:      at 5   (has read M0 to M4)
Analytics service bookmark:  at 7   (has read M0 to M6)
New Fraud service bookmark:  at 0   (starts from the beginning)
```

Reading **doesn't remove anything**. Each service reads at **its own speed**, and **independently**.

#### What makes it special

| Feature | What it means |
|---|---|
| **Retention** | Messages stay for a set time (for example 7 days), whether or not they were read |
| **Replay** | A consumer can **rewind its bookmark** and read old messages again |
| **Many independent readers** | Email, analytics, and fraud each get **every** message, with no extra setup |
| **Ordering** | Messages in a log are strictly ordered (within a partition, covered later) |
| **High throughput** | Reads and writes are **sequential** on disk, which is very fast (hundreds of thousands to millions of messages per second per cluster) |

#### Real example: Kafka in Java

```
// Producer
kafkaTemplate.send("order-events", order.getId(), json);

// Consumer (each groupId has its OWN bookmark)
@KafkaListener(topics = "order-events", groupId = "email-service")
public void onOrder(String json) { sendEmail(json); }

@KafkaListener(topics = "order-events", groupId = "analytics-service")
public void onOrder2(String json) { track(json); }
```

Both listeners receive **every message**, because they are in **different groups**.

#### What happens if a consumer crashes?

- Its **bookmark (offset)** was last saved at some point.
- When it restarts, it **resumes from the last saved bookmark**, and re-reads anything after it.

```
Email service processed up to offset 100, saved the bookmark at 98, then crashed
After restart: it resumes at 98 and re-processes 98, 99, 100  → duplicates are
    possible
```

#### Strengths and limits

| Strengths | Limits |
|---|---|
| **Replay and reprocessing:** fix a bug, then re-read last week's events | **No per-message features** like priorities or delays (a message is just a record in a log) |
| **Fan-out** to many services is natural | More **operational complexity** (a cluster to run, though managed services exist) |
| **Very high throughput** | Ordering is **per partition**, not global |
| **Ordering** within a key | A single slow message can **block the messages after it** in the same partition (head-of-line blocking) |
| New consumers can **catch up on history** | Per-message retry needs a **pattern** (retry topics), because there is no built-in one-by-one redelivery |
| Great as an **event backbone** and **audit trail** | Overkill for a few simple background jobs |

#### Best for

**Event streaming:** "this happened, and many services (now and in the future) care." Order events, click streams, change data capture, logs, metrics, and event sourcing.

### Side by side

|   | Queue **(SQS, RabbitMQ)** | Log **(Kafka)** |
|---|---|---|
| **Picture** | A to-do list | A diary with bookmarks |
| **After processing** | Message is **deleted** | Message is **kept** (until retention ends) |
| **Replay old messages** | **No** | **Yes** |
| **One message goes to** | **One** consumer | **Every** consumer group |
| **Many services need the same event** | Extra setup | **Natural** |
| **Ordering** | Weak with competing consumers | **Strong within a partition** |
| **Throughput** | Moderate | **Very high** |
| **Per-message delay, priority, routing** | **Yes** (RabbitMQ), delays (SQS) | **No** |
| **Retry one failed message** | Easy | Needs a pattern |
| **Add a new consumer later and read history** | **Hard** | **Easy** |
| **Complexity** | Lower | Higher |
| **Typical use** | **Tasks and jobs** | **Event streams** |

### A picture of the key difference

```
QUEUE:   Producer → [ M3 | M2 | M1 ] → worker takes M1 → M1 is deleted
                    one message → one worker

LOG:     Producer → [ M0 | M1 | M2 | M3 ]            (kept)
                         ↑ Email's bookmark          each reader reads ALL messages
                              ↑ Analytics' bookmark  at its own pace
```

### Two terms that cause confusion

#### Point-to-point vs publish-subscribe

|   | Point-to-point | Publish-subscribe (pub/sub) |
|---|---|---|
| Meaning | One message, **one** consumer | One message, **every** subscriber |
| Typical broker | A queue | A topic with several subscribers |
| Example | "Send this one email" | "OrderPlaced: tell everyone" |

- **A queue** is naturally point-to-point.
- **A log** is naturally pub/sub (each consumer group is a subscriber), **and** it can act like a queue **within** a group (the group's members share the work, which we'll cover in the next concept).

#### Smart broker vs smart consumer

|   | Queue (RabbitMQ) | Log (Kafka) |
|---|---|---|
| Who tracks progress? | **The broker** tracks what is delivered and acked | **The consumer** tracks its own offset |
| Result | The broker does more work per message | The broker is simple and fast, and the consumer is in charge |

### How to choose

| Question | If yes, think... |
|---|---|
| Is it a **job to be done once** by any worker? | **Queue** |
| Do **several services** need the same event? | **Log** |
| Might you need to **replay or reprocess** old events? | **Log** |
| Do you need **very high throughput** (hundreds of thousands per second)? | **Log** |
| Do you need **strict ordering** per entity (per order or per user)? | **Log** (with a partition key) |
| Do you need **delays, priorities, or complex routing** per message? | **Queue** (RabbitMQ) |
| Do you want **zero operations** and simple jobs? | **Managed queue** (SQS) |
| Do you need an **event backbone** between many teams? | **Log** |
| Not sure, and the system is small | A **managed queue** is often the simplest |

### Common real-world mix

Many companies use **both**:

```
Kafka  ← the event backbone (OrderPlaced, PaymentCompleted, ...) read by many
    services
SQS or RabbitMQ  ← task queues for specific jobs (send this email, resize this
    image)
```

For example, a service reads `OrderPlaced` from Kafka, then puts "send this email" on a task queue, so it can use per-message retries and delays.

### Famous tools in one table

| Tool | Shape | Notes |
|---|---|---|
| **Apache Kafka** | Log | The standard for event streaming. Often run as a managed service (Confluent, MSK, Aiven) |
| **Redpanda** | Log | Kafka-compatible, simpler to run |
| **Apache Pulsar** | Log, with queue features | Separates compute and storage, and supports multi-tenancy |
| **AWS Kinesis** | Log | Managed streams on AWS |
| **RabbitMQ** | Queue | Rich routing, per-message control |
| **AWS SQS** | Queue | Fully managed, very simple |
| **Google Pub/Sub, Azure Service Bus** | Managed messaging | Cloud-native, queue-like with topics |
| **Redis Streams** | Light log | Good for small, simple streaming |

### Before/after: how an answer sounds

**Before**

> "We'll use Kafka because it's the standard for messaging."

**After**

> "Order events are consumed by several services, such as email, analytics, search, and fraud, and we may want to replay them after a bug fix, so a log fits. Kafka keeps the events, and each service reads at its own pace with its own offset. For the 'send this email' jobs, which should run exactly once by any available worker, with retries and delays, I'd use a task queue like SQS."

### Remember this

- **Queue:** a to-do list. A message goes to **one** consumer, and is **deleted** after an ack. Great for **tasks**.
- **Log:** a diary. Messages are **kept**, and each consumer group has its **own offset**. Great for **events, fan-out, replay, and high throughput**.
- **Replay and many readers** are the log's superpowers. **Per-message delays, priorities, and routing** are the queue's.
- Many systems use **both**: Kafka for events, a queue for jobs.
- **Don't pick by popularity.** Pick by the access pattern.

### Quick self-check

Your team finds a bug in how analytics counted yesterday's orders. They want to **re-process all of yesterday's order events** after fixing it. Which shape supports that, and why?

*(Answer: A **log** (like Kafka). Messages are **kept** after being read, so the analytics consumer can **rewind its offset** to yesterday and re-process. A queue **deletes** messages once acknowledged, so the history would be gone.)*

## Concept 3 (Part 1 of 4): Kafka Basics, Topics, Partitions, and Offsets

### The idea in one line

Kafka stores messages in **named logs called topics**, and splits each topic into **partitions**, so many machines can share the work. Each message in a partition has a position number called an **offset**.

### The big picture first

```
Producers ──→  ┌────────────── Kafka cluster ───────────────┐  ──→ Consumers
(send)         │  Broker 1      Broker 2      Broker 3      │      (read)
               │  (a server)    (a server)    (a server)    │
               └─────────────────────────────────────────────┘
```

| Word | Meaning |
|---|---|
| **Broker** | One Kafka **server**. It stores data and serves clients |
| **Cluster** | A group of brokers working together (usually 3 or more) |
| **Topic** | A **named stream** of messages, like a folder or a category (`order-events`, `payments`) |
| **Partition** | One **slice** of a topic. A topic has one or more partitions |
| **Offset** | The **position number** of a message inside a partition (0, 1, 2, 3...) |
| **Producer** | A client that **writes** messages |
| **Consumer** | A client that **reads** messages |

### Topics: named streams

A **topic** groups messages of one kind.

```
Topic "order-events":     OrderPlaced, OrderPaid, OrderShipped ...
Topic "payment-events":   PaymentAuthorized, PaymentFailed ...
Topic "user-clicks":      a click, a click, a click ...
```

Producers write to a topic. Consumers read from a topic. A topic is **not a single file**. It is made of partitions.

### Why partitions? The problem with one log

Imagine `order-events` was **one log on one server**:

| Problem | Why |
|---|---|
| **Throughput limit** | One machine's disk and network cap how many messages per second you can write |
| **Storage limit** | All the data must fit on one machine |
| **Reading limit** | Only **one consumer** can read a single log in order, so you can't spread the reading work |
| **No fault tolerance** | If that machine dies, the topic is gone |

**The fix:** split the topic into **partitions**, and spread them across brokers. This is **sharding** (Day 5), applied to a log.

```
Topic "order-events" with 3 partitions:

Broker 1:   Partition 0:  [ m0 | m1 | m2 | m3 | m4 ...]
Broker 2:   Partition 1:  [ m0 | m1 | m2 | m3 ...]
Broker 3:   Partition 2:  [ m0 | m1 | m2 | m3 | m4 | m5 ...]
```

Now:

- **Writes** spread across 3 brokers (3x the throughput).
- **Storage** spreads across 3 disks.
- **Reading** can be done by 3 consumers **in parallel**, one per partition.

### What a partition is

A partition is an **append-only log**: new messages are added at the **end**, and **existing messages never change**.

```
Partition 0:

offset:   0     1     2     3     4     5     ← next message goes here (offset 6)
        [ m0 ][ m1 ][ m2 ][ m3 ][ m4 ][ m5 ]
        oldest                         newest
```

- Writes are **sequential** (always at the end). This is why Kafka is so fast, because sequential disk writes are much faster than random ones (Day 1: latency numbers).
- A partition is **stored as files on disk**, in chunks called **segments**.
- Messages are **immutable**. You can't edit or delete a single message. They leave only when the retention rules remove old segments.

### Offsets: the position numbers

Each message in a partition gets an **offset**, a number that goes up by 1.

```
Partition 0:   offset 0 → m0
               offset 1 → m1
               offset 2 → m2
```

**Important facts:**

- An offset is **unique within one partition**, not across the whole topic. So "offset 5" exists in **every** partition.
- To identify a message exactly, you need **topic + partition + offset**.
- The offset only ever **goes up**. It is **never reused**.
- A consumer's **bookmark** is "the next offset I want to read."

```
order-events / partition 1 / offset 42   ← one exact message
```

### What is inside a message (a record)

```
┌─────────────────────────────────────────────────────┐
│ Key        "order-1001"       (optional, used to pick the partition)
│ Value      { "orderId": 1001, "total": 499.0, ... }  (the payload)
│ Headers    traceId=abc123, source=order-service      (optional metadata)
│ Timestamp  2026-10-09T10:00:00Z
│ Offset     42                 (assigned by the broker)
└─────────────────────────────────────────────────────┘
```

| Part | Purpose |
|---|---|
| **Key** | Decides **which partition** the message goes to. Messages with the **same key** go to the **same partition**, so they stay in order |
| **Value** | The actual data (JSON, Avro, Protobuf). Kafka treats it as plain bytes |
| **Headers** | Extra info such as a trace ID, or the event type |
| **Timestamp** | When the message was created (or written) |

### How a producer picks the partition

| Situation | What happens |
|---|---|
| **A key is given** | `partition = hash(key) % number_of_partitions`. The same key always goes to the same partition |
| **No key** | Kafka spreads messages across partitions (round robin, or in "sticky" batches), so there is **no ordering** between messages |
| **You set a partition yourself** | The message goes exactly there (rarely used) |

```
Key "order-1001" → hash → partition 2   (always)
Key "order-1002" → hash → partition 0   (always)
Key "order-1001" again → partition 2    (same one, so it stays in order)
```

This is the **hash partitioning** from Day 5. The **key choice** is as important as a shard key (we'll cover it in the ordering concept).

### Producing and consuming (Java)

**Producer:**

```
ProducerRecord<String, String> record =
    new ProducerRecord<>("order-events", "order-1001", json);   // topic, key, value

producer.send(record, (metadata, ex) -> {
    if (ex == null) {
        System.out.println("Stored at partition " + metadata.partition()
            + ", offset " + metadata.offset());
    }
});
```

**Consumer:**

```
consumer.subscribe(List.of("order-events"));

while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
    for (ConsumerRecord<String, String> r : records) {
        System.out.println(r.partition() + "/" + r.offset() + ": " + r.value());
    }
}
```

### How long messages are kept (retention)

Kafka doesn't delete a message when it is read. It deletes by **rules**:

| Rule | Setting | Meaning |
|---|---|---|
| **Time** | `retention.ms` (default 7 days) | Remove segments older than this |
| **Size** | `retention.bytes` | Remove old segments when the partition exceeds this size |
| **Compaction** | `cleanup.policy=compact` | Keep **only the latest message per key** (like a table of current values), instead of everything |

- Retention is per **topic**, and you can choose **hours, days, or forever**.
- A **compacted** topic acts like a **changelog**: the latest value for each key survives (a good fit for "current state of each user").

### Choosing the number of partitions (a first look)

| More partitions means | Less partitions means |
|---|---|
| **Higher throughput** (more parallel writes) | Less overhead |
| **More consumer parallelism** (up to one consumer per partition) | Simpler operations |
| More open files, memory, and **slower failovers** | Lower maximum parallelism |

**Key facts:**

- You can **increase** the partition count later, but it **changes** **`hash(key) % N`**, so the same key may move to a different partition (this breaks ordering for existing keys). It is a **planned change**, not a casual one.
- You **cannot decrease** partitions without recreating the topic.
- A rough starting rule: **target throughput ÷ throughput per partition**, then round up for growth (a single partition can often take about 10 MB per second of writes, and a consumer usually handles less than that).
- A common starting point for a busy topic is **6 to 30 partitions**. Not hundreds without a reason.

**Example:** you need 100 MB per second, and each partition handles about 10 MB per second, so you need about **10 partitions**, and perhaps **15 to 20** to leave room to grow.

### Worked example: the order-events topic

```
Topic: order-events, 3 partitions, key = orderId

order 1001 → hash → partition 2 : OrderPlaced(offset 0), OrderPaid(offset 1),
    OrderShipped(offset 2)
order 1002 → hash → partition 0 : OrderPlaced(offset 0), OrderPaid(offset 1)
order 1003 → hash → partition 1 : OrderPlaced(offset 0)
```

- All events of **order 1001** are in **partition 2**, in the order they were sent.
- Different orders are spread across partitions, so the load is shared.
- A consumer reading **partition 2** sees order 1001's events **in order**.

### Before/after: how an answer sounds

**Before**

> "We'll put the order events in a Kafka topic."

**After**

> "I'd create an order-events topic with 12 partitions, keyed by order ID. Events for the same order always go to the same partition, so they stay in order, and different orders spread across partitions for throughput. Messages are retained for 7 days, so a new service can catch up, or we can replay after a bug fix."

### Remember this

- A **topic** is a named stream. It is split into **partitions**, spread across **brokers**.
- A **partition** is an **append-only, ordered log** with an **offset** for each message. Writes are **sequential**, which makes Kafka fast.
- **Offsets are per partition.** To locate a message, you need **topic + partition + offset**.
- The **key** picks the partition: `hash(key) % partitions`. **Same key means same partition**.
- Messages stay until **retention** removes them (time, size, or **compaction** to keep the latest per key).
- **More partitions** means more parallelism, but you can't easily change the count later.

### Quick self-check

A topic has 6 partitions, and you send three messages with the **same key** `user-42`, and one with the key `user-77`. Which messages are guaranteed to be in order relative to each other?

*(Answer: The **three** **`user-42`** **messages**, because the same key always goes to the **same partition**, which keeps them in order. The `user-77` message may be in a different partition, so there is **no ordering guarantee** between it and the others.)*

## Concept 3 (Part 2 of 4): Consumer Groups and Offset Commits

### The idea in one line

A **consumer group** is a **team of consumers that share the work** of reading a topic. Kafka gives each partition to **one member of the team**, and the team keeps a shared bookmark (offset) per partition.

### The problem it solves

A topic has 6 partitions and gets 60,000 messages per second. One consumer can process only about 10,000 per second.

```
One consumer:  can handle 10,000/s, but 60,000/s are arriving → the backlog grows
    forever
```

We need **several consumers reading in parallel**, **without two of them processing the same message**.

### The idea: a consumer group

Consumers that share a **`group.id`** form a group. Kafka divides the topic's **partitions** among the group's members.

**The rules:**

1. **Each partition is assigned to exactly one consumer** in the group.
2. **One consumer can have several partitions.**
3. So **within a group, each message is processed by only one consumer**. (Like a queue.)
4. **Different groups are independent**, and each group gets **every message**. (Like pub/sub.)

```
Topic "order-events" (6 partitions)

Group "email-service" (3 consumers)         Group "analytics" (1 consumer)
  Consumer A:  P0, P1                         Consumer X:  P0, P1, P2, P3, P4, P5
  Consumer B:  P2, P3
  Consumer C:  P4, P5
```

- Inside `email-service`, the 3 consumers **split** the 6 partitions, so each message is handled **once** by the group.
- `analytics` is a **separate group**, so it also gets **all** the messages, at its own pace.

**This is the key idea:** a consumer group gives you a **queue inside a group** (shared work), and **pub/sub across groups** (every group gets everything).

### The maximum parallelism rule

**Within one group, you can use at most as many active consumers as there are partitions.**

| Partitions | Consumers in the group | What happens |
|---|---|---|
| 6 | 3 | Each consumer gets 2 partitions |
| 6 | 6 | Each consumer gets 1 partition (maximum parallelism) |
| 6 | **9** | **6 work, and 3 sit idle** (there is nothing left to assign) |
| 6 | 1 | One consumer gets all 6 partitions |

```
6 partitions, 9 consumers:

Consumer 1: P0     Consumer 4: P3     Consumer 7: (idle)
Consumer 2: P1     Consumer 5: P4     Consumer 8: (idle)
Consumer 3: P2     Consumer 6: P5     Consumer 9: (idle)
```

**So the partition count sets your ceiling.** This is why you plan partitions for your **future** consumer needs.

### Rebalancing: when the team changes

Consumers join, leave, or crash. Kafka **redistributes the partitions** among the members who remain. This is called a **rebalance**.

```
Before:  A: P0,P1   B: P2,P3   C: P4,P5
C crashes.
After:   A: P0,P1,P4   B: P2,P3,P5
```

#### Who coordinates it?

- A broker acts as the **group coordinator** for each group.
- Consumers send **heartbeats** to say "I'm alive." If heartbeats stop for longer than `session.timeout.ms` (for example 45 seconds), the consumer is treated as **dead**, and a rebalance starts.
- A consumer must also call `poll()` regularly. If the gap between polls exceeds `max.poll.interval.ms` (default 5 minutes), it is removed from the group (it is assumed to be **stuck**).

#### Why rebalances matter

| Effect | Why it hurts |
|---|---|
| **Processing pauses** | In the classic ("eager") protocol, **all** consumers stop while partitions are reassigned (the "stop the world" effect) |
| **Duplicate work** | A partition that moves may re-process messages that weren't committed yet |
| **Lag spikes** | A burst of backlog builds up during the pause |

**Reducing the pain:**

- Use **cooperative (incremental) rebalancing** (`CooperativeStickyAssignor`), which moves only the affected partitions, and lets the others keep working.
- Use **static membership** (`group.instance.id`), so a consumer that restarts quickly **keeps its partitions** with no rebalance.
- Keep `max.poll.records` and processing time **small enough** that a consumer never looks stuck.
- **Don't scale consumers up and down too often.**

### Offsets and commits: how the group remembers its place

The group needs to remember **how far it has read in each partition**. This bookmark is the **committed offset**.

```
Consumer group "email-service", topic "order-events":

  partition 0: committed offset = 120   (next time, start reading at 120)
  partition 1: committed offset = 98
  ...
```

- Committed offsets are stored **in Kafka itself**, in a special internal topic named **`__consumer_offsets`**.
- After a **restart or rebalance**, the consumer asks "where did this group stop in this partition?" and **resumes there**.

#### What "commit" really means

> **Committing offset N means: "I have fully processed everything before N. Start reading at N next time."**

When you should commit is the **most important decision** for reliability.

#### The three ways to commit

#### Option 1: Auto-commit (the default)

```
enable.auto.commit=true
auto.commit.interval.ms=5000
```

The client **commits automatically every 5 seconds**, for whatever `poll()` has returned so far.

**The danger:** a commit can happen **before your processing finishes**.

```
poll() returns messages 100-109 → auto-commit says "I'm at 110"
Your code is processing message 105... and the app crashes

After restart: the group resumes at 110 → messages 105 to 109 are LOST (never
    processed)
```

Auto-commit can cause **message loss** (or duplicates, if timing goes the other way). Use it only for **non-critical** data.

#### Option 2: Manual commit **after** processing (the usual choice)

```
enable.auto.commit=false
```

```
while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));

    for (ConsumerRecord<String, String> r : records) {
        process(r);                    // 1. do the work FIRST
    }

    consumer.commitSync();             // 2. THEN commit
}
```

**What happens on a crash:**

```
Processed 100-104, crashed before the commit
After restart: resumes from the last commit (100) → re-processes 100 to 104
→ nothing is lost, but there are DUPLICATES
```

This gives **at-least-once** delivery (the next concept covers it in detail).

#### Option 3: Manual commit **before** processing

```
consumer.commitSync();      // commit first
process(records);           // then process
```

If the app crashes **during** processing, those messages are **never processed** after restart. This is **at-most-once** (messages can be lost, but never duplicated).

#### Summary of commit timing

| When you commit | If you crash mid-way | Result |
|---|---|---|
| **After** processing | Messages are **re-processed** | **At-least-once** (duplicates possible, no loss) |
| **Before** processing | Messages are **skipped** | **At-most-once** (loss possible, no duplicates) |

#### commitSync vs commitAsync

|   | `commitSync()` | `commitAsync()` |
|---|---|---|
| Waits for the result? | **Yes** (blocks) | **No** (returns at once) |
| Retries on failure? | **Yes** (automatically, for retriable errors) | **No** |
| Speed | Slower | Faster |
| Typical use | Safer. Use on **shutdown** and for important commits | Use **in the main loop**, with a final `commitSync()` on shutdown |

```
try {
    while (running) {
        records = consumer.poll(Duration.ofMillis(500));
        process(records);
        consumer.commitAsync();       // fast, in the loop
    }
} finally {
    consumer.commitSync();            // make sure the last commit lands
    consumer.close();
}
```

#### Committing per batch vs per message

- **Per batch** (after each `poll()`) is the usual choice. It is faster, and the cost of a crash is a small batch to redo.
- **Per message** is slower (many commits), but means **less rework** after a crash.
- You can commit **specific offsets**: `consumer.commitSync(Map.of(partition, new OffsetAndMetadata(lastOffset + 1)))`. Note the **`+ 1`**: you commit the **next** offset to read.

#### Spring Kafka (what most Java projects use)

```
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=MANUAL        # or RECORD / BATCH
```

```
@KafkaListener(topics = "order-events", groupId = "email-service")
public void onOrder(String json, Acknowledgment ack) {
    process(json);
    ack.acknowledge();        // commit after successful processing
}
```

With the default `BATCH` (or `RECORD`) ack mode, Spring commits **after your listener method returns successfully**, which gives at-least-once behaviour without extra code.

### Where a new group starts reading: auto.offset.reset

When a group has **no committed offset** (a brand-new group, or offsets expired), where should it start?

| Setting | Meaning | Use when |
|---|---|---|
| `earliest` | Start from the **oldest** retained message | You need **all history** (a new analytics or search-indexing service) |
| `latest` (the default) | Start from **new messages only** | You only care about what happens **from now on** |
| `none` | **Throw an error** | You want to be forced to set the starting point |

**Careful:** `latest` can silently **skip** messages that arrived between "deploy" and "first poll."

### Resetting and replaying (the superpower)

Because offsets are just numbers, you can **move a group's bookmark**:

```
# Replay the whole topic for a group (the consumers must be stopped first)
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
    --group analytics --topic order-events \
    --reset-offsets --to-earliest --execute

# Or go back to a point in time
... --reset-offsets --to-datetime 2026-10-08T00:00:00.000 --execute
```

Use this to **reprocess after a bug fix**, or to **skip a poison backlog**. Make sure consumers are **idempotent** first (next concepts).

### Two groups, one topic: a worked example

```
Topic "order-events" (4 partitions)

Group "email-service"  (2 consumers):      offsets: P0=500, P1=480, P2=510, P3=495
Group "search-indexer" (4 consumers):      offsets: P0=300, P1=290, P2=305, P3=298
```

- Both groups read **the same messages**.
- The search indexer is **slower**, so it is **behind** (lower offsets).
- Neither group affects the other. Each has its **own offsets**.

### Before/after: how an answer sounds

**Before**

> "We'll run several consumers to process the orders faster."

**After**

> "I'd run the email service as a consumer group, so its instances share the topic's 12 partitions, and each order event is handled by only one instance. The search indexer is a separate group, so it gets every event at its own pace. We disable auto-commit and commit offsets only after processing succeeds, which gives at-least-once delivery and means a crash re-processes a small batch instead of losing messages. We use cooperative rebalancing and static membership, so deployments don't stop the world."

### Remember this

- **Consumer group** = consumers that share a `group.id`. **Each partition goes to one consumer in the group.**
- **Within a group:** shared work (like a queue). **Across groups:** every group gets everything (like pub/sub).
- **Max parallelism = number of partitions.** Extra consumers sit idle.
- **Rebalancing** reassigns partitions when members change. Use **cooperative rebalancing** and **static membership** to reduce pauses.
- **Committed offset N** means "everything before N is done."
- **Commit after processing** gives **at-least-once**. **Commit before** gives **at-most-once**. **Auto-commit** can lose messages.
- `auto.offset.reset`: **earliest** (all history) or **latest** (new only). You can **reset offsets** to replay.

### Quick self-check

A topic has **4 partitions**, and you start **6 consumers** in the same group. How many consumers are working, and what would you change to use all 6?

*(Answer: Only **4 consumers** work, and **2 sit idle**, because each partition goes to one consumer in the group. To use all 6, **increase the partition count to at least 6** (planning for the key-ordering effect of changing it).)*

## Concept 3 (Part 3 of 4): Replication in Kafka (Leaders, Followers, ISR, and acks)

### The idea in one line

Each Kafka partition is **copied to several brokers**. One copy is the **leader** (it handles reads and writes), and the others are **followers** that stay in sync. If the leader's broker dies, **a follower takes over**, so no data is lost.

This is the **leader-follower replication** from Day 5, applied to every partition.

### The problem

A partition lives on **one broker**. If that broker dies:

- The partition is **unavailable** (nobody can read or write it).
- The data on its disk could be **lost forever**.

With hundreds of partitions on many brokers, **some broker will fail** (hardware, network, a bad deployment). Replication makes that survivable.

### The idea: replicas

Each partition has a **replication factor** (RF). With RF = 3, every partition has **3 copies** on **3 different brokers**.

```
Topic "order-events", 3 partitions, replication factor 3, on 3 brokers:

            Broker 1        Broker 2        Broker 3
P0:         Leader          Follower        Follower
P1:         Follower        Leader          Follower
P2:         Follower        Follower        Leader
```

- Each partition has **one leader** and **two followers**.
- The leaders are **spread across brokers**, so the load is shared (every broker is a leader for some partitions).

### The rules

| Rule | Detail |
|---|---|
| **All reads and writes go to the leader** | Followers are not used by normal clients (by default) |
| **Followers copy the leader** | They continuously **fetch** new messages from the leader, in order, and append them to their own log |
| **If the leader fails, a follower is promoted** | The cluster elects a new leader from the **in-sync replicas** |
| **Replicas live on different brokers** | (And ideally in different racks or availability zones) |

```
Producer ──write──→ Leader (Broker 1)
                       │  followers fetch the new data
                ┌──────┴──────┐
                ↓             ↓
          Follower (B2)   Follower (B3)
```

### ISR: the in-sync replicas

Not all followers are always up to date. A slow or disconnected follower falls behind.

**ISR (in-sync replicas)** = the set of replicas (including the leader) that are **fully caught up** with the leader.

```
Partition P0, RF = 3:
   Leader (B1) ................ in sync
   Follower (B2) .............. in sync
   Follower (B3) .............. behind (slow disk)   → removed from the ISR

ISR = {B1, B2}
```

- A follower is **removed from the ISR** if it hasn't caught up within `replica.lag.time.max.ms` (default about 30 seconds).
- It **rejoins the ISR** when it catches up again.
- **Only ISR members can become the new leader**, so a promoted follower **has all the committed data**.

### When is a message "committed"?

A message is **committed** when **all replicas in the ISR** have it. Consumers can only read **committed** messages (up to the **high watermark**).

```
Leader log:      [ m0 | m1 | m2 | m3 | m4 ]
Follower B2:     [ m0 | m1 | m2 | m3 | m4 ]
Follower B3:     [ m0 | m1 | m2 | m3 ]         (one message behind)

High watermark: m4 is committed only when B2 and B3 (both in the ISR) have it.
Consumers can read up to the high watermark.
```

This guarantees that **a consumer never reads a message that could later disappear** during a failover.

### Producer acknowledgements: acks

The producer chooses **how many replicas must confirm** before a write counts as successful. This is the **sync vs async replication** trade-off from Day 5.

| `acks` | Meaning | Speed | Safety |
|---|---|---|---|
| **`0`** | Don't wait for any confirmation ("fire and forget") | **Fastest** | **Can lose messages** silently |
| **`1`** | Wait for the **leader only** to write it | Fast | A message can be **lost** if the leader dies before followers copy it |
| **`all`** (or `-1`) | Wait for **all in-sync replicas** | Slower (a little) | **Safest.** No loss while at least one ISR copy survives |

```
acks=1:    Producer → Leader writes → "OK!" → leader crashes before the followers
    copy → message LOST
acks=all:  Producer → Leader writes → followers copy → all ISR ack → "OK!" → safe if
    the leader crashes
```

**Kafka 3.0 and later default to** **`acks=all`** (together with idempotence on), but check your client version, and set it explicitly for important data.

### min.insync.replicas: a vital safety setting

`acks=all` means "all replicas **currently in the ISR**." But what if the ISR shrinks to **just the leader**? Then `acks=all` is only as safe as `acks=1`.

**`min.insync.replicas`** **(min ISR)** sets the **minimum ISR size** required to accept a write with `acks=all`.

```
Replication factor = 3
min.insync.replicas = 2
acks = all
```

| ISR size | What happens to writes |
|---|---|
| 3 (all in sync) | Accepted |
| 2 (one follower lagging or down) | **Accepted** (min ISR of 2 is met) |
| 1 (only the leader) | **Rejected** with `NotEnoughReplicasException` |

So the system **refuses to accept data it can't protect**. This is a **consistency over availability** choice (CAP, Day 4).

#### The standard safe recipe

| Setting | Value | Why |
|---|---|---|
| `replication.factor` | **3** | Survives the loss of 1 broker (or 2, with some trade-offs) |
| `min.insync.replicas` | **2** | A write is on at least **two** brokers before it is confirmed |
| Producer `acks` | **`all`** | Wait for the in-sync replicas |
| `enable.idempotence` | **`true`** | No duplicates from producer retries |
| `unclean.leader.election.enable` | **`false`** | Never promote an out-of-sync replica (below) |

**What this tolerates:** one broker can fail with **no data loss and no write outage**. If two brokers fail, writes are **rejected** instead of risking loss.

#### Why not RF = 2?

With RF = 2 and min ISR = 2, **losing one broker blocks all writes**. With min ISR = 1, you can lose data. So RF = 3 is the common minimum for important data.

### Leader election: what happens when a broker dies

```
1. Broker 1 (leader of P0) crashes.
2. The cluster controller notices (heartbeat lost, or a session timeout).
3. For each partition whose leader was on Broker 1, a new leader is chosen from the
    ISR.
4. Producers and consumers learn the new leader (they refresh their metadata) and
    carry on.
```

- This usually takes **seconds** (it is faster with KRaft, which we'll cover below).
- Clients **retry** automatically, so applications often see only a short pause.
- Messages that were **committed** (replicated to the ISR) **survive**.

#### Unclean leader election (the dangerous option)

**What if all the ISR members are dead**, and only an **out-of-sync** replica is alive?

| Setting | Behaviour |
|---|---|
| `unclean.leader.election.enable=false` (the safe default) | The partition stays **offline** until an ISR member returns. **No data loss, but unavailable** |
| `unclean.leader.election.enable=true` | An **out-of-sync** replica becomes leader. The partition is **available**, but **messages it didn't have are lost** |

This is the **availability vs durability** choice again. For orders and payments, keep it **false**. For low-value data (clicks, logs), `true` may be acceptable.

#### Preferred leaders and balance

Kafka tracks a **preferred leader** for each partition, so leaders stay **evenly spread** across brokers. After a failure and recovery, it can **move leadership back** (automatic leader rebalancing), so no broker ends up with all the load.

### Followers can't help with reads (by default)

Unlike a database with read replicas (Day 5), **consumers read from the leader**. Followers exist for **safety**, not for read scaling.

(Newer Kafka versions allow **follower fetching** (`client.rack`), so consumers can read from a **nearby replica** to save cross-zone network cost. It is an optimisation, not the default.)

### KRaft: Kafka without ZooKeeper

Older Kafka used **ZooKeeper** to store cluster metadata and elect a controller. Modern Kafka uses **KRaft** (Kafka Raft).

|   | ZooKeeper mode (older) | KRaft mode (current) |
|---|---|---|
| Metadata stored in | A separate ZooKeeper cluster | **Kafka itself** (a metadata log) |
| Controller election | Through ZooKeeper | **Raft consensus** among controller nodes |
| Systems to run | **Two** (Kafka and ZooKeeper) | **One** |
| Failover and scale | Slower, and limited in partitions | **Faster**, scales to many more partitions |
| Status | Removed in newer versions (Kafka 4.0) | The standard |

You met **Raft** in the distributed systems ideas on Day 4. KRaft uses it to **agree on cluster state** with a majority of controllers. For new systems, **use KRaft**.

### Sizing the cluster

| Question | Guideline |
|---|---|
| **How many brokers?** | At least **3** (so RF = 3 can place each replica on a different broker), often more for throughput |
| **Replication factor?** | **3** for important data |
| **Disk space?** | Daily data × retention days × **RF** (replication triples the storage), plus headroom |
| **Network?** | **Replication traffic** adds to the load (each write is sent to followers too) |
| **Spread across zones?** | Yes. Place replicas in **different availability zones** (`broker.rack`), so a zone failure doesn't remove all copies |

**Example:** 100 GB per day, 7 days retention, RF = 3:

```
100 GB × 7 × 3 = 2.1 TB of disk, plus 30 to 40% headroom, so about 3 TB total
```

### Putting the safe setup together (Java producer)

```
Properties props = new Properties();
props.put("bootstrap.servers", "b1:9092,b2:9092,b3:9092");
props.put("acks", "all");                          // wait for the in-sync replicas
props.put("enable.idempotence", "true");           // no duplicates on retry
props.put("retries", Integer.MAX_VALUE);           // retry on transient errors
props.put("delivery.timeout.ms", "120000");        // give up after 2 minutes
props.put("max.in.flight.requests.per.connection", "5");  // safe with idempotence
```

Topic creation:

```
kafka-topics.sh --create --topic order-events \
  --partitions 12 --replication-factor 3 \
  --config min.insync.replicas=2
```

### Before/after: how an answer sounds

**Before**

> "Kafka is replicated, so we won't lose data."

**After**

> "Each partition has three replicas on different brokers and availability zones, with min.insync.replicas set to 2. The producer uses acks=all with idempotence on, so a write is confirmed only after at least two in-sync replicas have it. If a broker dies, a new leader is chosen from the in-sync replicas, so committed messages survive and the producer just retries for a few seconds. Unclean leader election is off for the order events, because I'd rather pause writes than lose orders. If two brokers fail, writes are rejected instead of risking loss."

### Remember this

- **Replication factor 3**: each partition has a **leader** (reads and writes) and **followers** (copies).
- **ISR** = replicas that are caught up. **Only ISR members can lead.** A message is **committed** when all ISR members have it.
- **`acks=0`** (no wait), **`acks=1`** (leader only, can lose data), **`acks=all`** (all in-sync replicas, safest).
- **`min.insync.replicas=2`** with **RF=3** and **`acks=all`** is the standard safe recipe. Writes are **rejected** if the ISR shrinks too far.
- **Unclean leader election** trades **durability for availability**. Keep it **off** for important data.
- **KRaft** replaces ZooKeeper. **Spread replicas across zones.** Disk need is multiplied by the replication factor.

### Quick self-check

A topic has RF = 3, `min.insync.replicas = 2`, and producers use `acks=all`. Two brokers fail, leaving only the leader alive. What happens to new writes, and why is that a good thing?

*(Answer: Writes are **rejected** (`NotEnoughReplicasException`), because the ISR has only 1 member, which is below the minimum of 2. That is good because Kafka **refuses to accept data it can't protect**, so a leader crash right then would not lose confirmed messages. It chooses **consistency over availability**.)*

## Concept 3 (Part 4 of 4): The Kafka Picture, Why It Is Fast, and the Producer Side

### The idea in one line

Kafka is fast because it does **simple things in the way hardware likes best**: sequential writes, batching, compression, and letting the operating system cache. On the producer side, the main controls are **batching, compression, retries, and idempotence**.

### All the parts in one picture

```
 Producers                  Kafka cluster                       Consumers
┌─────────┐    ┌──────────────────────────────────┐    ┌──────────────────┐
│ Order   │───→│ Broker 1     Broker 2    Broker 3│───→│ Group "email"    │
│ service │    │ P0 leader    P0 foll.    P0 foll.│    │  consumer A: P0,P1│
│         │    │ P1 foll.     P1 leader   P1 foll.│    │  consumer B: P2  │
│ Payment │───→│ P2 foll.     P2 foll.    P2 lead.│    ├──────────────────┤
│ service │    │                                  │───→│ Group "analytics"│
└─────────┘    │ KRaft controllers manage metadata│    │  consumer X: all │
               └──────────────────────────────────┘    └──────────────────┘
```

### The ecosystem around Kafka (good to name)

| Piece | What it does |
|---|---|
| **Schema Registry** | Stores message schemas (Avro, Protobuf, JSON Schema), and checks that changes stay **compatible** |
| **Kafka Connect** | Moves data **in and out of Kafka** with ready-made connectors (databases, S3, Elasticsearch). **Debezium** (CDC) is a Connect source |
| **Kafka Streams / ksqlDB / Flink** | **Process streams**: filter, join, aggregate in windows |
| **MirrorMaker** | Copies topics between clusters (disaster recovery, multi-region) |

### Why Kafka is fast

#### 1. Sequential disk writes

Every partition is an **append-only log**. Writing at the end is **sequential**, which a disk can do at hundreds of MB per second, while random writes are far slower (Day 1: latency numbers).

#### 2. The operating system's page cache

Kafka doesn't keep its own big cache in the JVM. It writes to files, and the **operating system keeps recently written and read data in RAM** (the page cache).

```
Producer writes  → goes to the page cache (RAM) → flushed to disk by the OS later
Consumer reads   → usually served straight from the page cache (RAM), with no disk
    read
```

A consumer that is **keeping up** reads data that was written moments ago, so it comes from **memory**. This is why Kafka needs **plenty of free RAM** for the OS, and a **modest JVM heap** (often 6 to 8 GB).

#### 3. Zero-copy transfer

Normally, sending a file over the network copies the data several times (disk, kernel, application, kernel, network). Kafka uses the `sendfile` system call to send data **from the page cache straight to the network card**, skipping the application. Less CPU, less copying.

*(This works when the data is sent as stored. With TLS, the data must be encrypted in the application, so zero-copy is lost, which is a cost of encryption.)*

#### 4. Batching everywhere

Kafka **groups many messages** into **batches** for the network, for the disk, and for compression. One batch of 1,000 messages costs far less than 1,000 separate sends.

#### 5. Compression

Batches are **compressed as a whole**, so network and disk use fall (often 3 to 5x for JSON), and the broker typically stores the batch **as received**, without recompressing.

#### 6. Partitioning and a simple broker

Work is spread over partitions and brokers, and brokers do **little per message**: append, serve, replicate. Consumers track their own offsets (Concept 2).

#### What this means in numbers (rough guide)

A modest cluster handles **hundreds of thousands of messages per second**, and a large one **millions**. Real numbers depend on message size, replication, and hardware, so always **measure** with your own messages.

### The producer: what happens when you call send()

```
send(record)
   │
   ▼
1. Serialize the key and value (to bytes)
2. Pick the partition  (hash of the key, or sticky for no key)
3. Add the record to a batch for that partition, held in the producer's memory
4. A background sender thread ships full (or waited-long-enough) batches to the
    leader broker
5. The leader writes, followers replicate, and the producer gets the acknowledgement
    (per acks)
6. Your callback runs (success, or an error)
```

**`send()`** **returns right away.** The real work happens in the background. This is why a producer can send a very large number of messages per second.

#### Key batching settings

| Setting | Meaning | Effect |
|---|---|---|
| `batch.size` (default 16 KB) | Maximum size of a batch per partition | Bigger batches mean **higher throughput** |
| `linger.ms` (older default 0, newer versions a few ms) | How long to **wait** for more records before sending a batch | A small wait (5 to 20 ms) fills batches, and **boosts throughput**, at the cost of a little latency |
| `buffer.memory` (default 32 MB) | Total memory for unsent records | If it fills up, `send()` **blocks**, then fails after `max.block.ms` |
| `compression.type` | `none`, `gzip`, `snappy`, `lz4`, `zstd` | Less network and disk. **`lz4`** or **`zstd`** are common choices |

**The trade-off in one line:** wait a little (`linger.ms`) to send fewer, bigger batches. **Throughput up, latency slightly up.**

```
linger.ms = 0:   send each message at once → many tiny requests → lower throughput
linger.ms = 10:  wait up to 10 ms to gather messages → fewer, bigger requests → much
    higher throughput
```

#### Compression choices

| Type | Speed | Ratio | Typical use |
|---|---|---|---|
| `gzip` | Slow | High | Rarely, when bandwidth is very costly |
| `snappy` | Fast | Medium | Older default choice |
| **`lz4`** | **Very fast** | Medium | A good general default |
| **`zstd`** | Fast | **High** | A great balance in modern setups |

### Retries, ordering, and duplicates (a classic trap)

#### The problem

A network blip means the producer **doesn't get an acknowledgement**, so it **retries**. But the first attempt may have **actually succeeded**.

```
Producer sends m5 → broker writes m5 → the ack is lost → producer retries → broker
    writes m5 AGAIN
Result: m5 appears twice in the log (a duplicate)
```

And with several requests **in flight** at once, a retry can **reorder** messages:

```
Batch A (m1,m2) fails and is retried. Batch B (m3,m4) succeeds meanwhile.
Result in the log: m3, m4, m1, m2   ← out of order
```

#### The fix: the idempotent producer

```
enable.idempotence=true
```

How it works:

- The broker gives each producer a **producer ID (PID)**.
- Each message in a partition carries a **sequence number**.
- The broker **remembers the last sequence number per producer and partition**. A repeated or out-of-sequence message is **dropped** (a duplicate) or rejected (a gap).

```
PID 7, partition 2:  seq 41 ✔, seq 42 ✔, seq 42 again → ignored (duplicate), seq 44
    → error (gap, so retry)
```

**What it gives you:**

- **No duplicates from retries**, within one producer session and partition.
- **Order is preserved**, even with up to **5 requests in flight** (`max.in.flight.requests.per.connection ≤ 5`).
- It is **on by default** in Kafka 3.0+ clients, and needs `acks=all`.

**What it does NOT cover:**

- A **restarted** producer gets a **new PID**, so duplicates across restarts aren't caught.
- Duplicates caused by **your application** sending the same business event twice.
- Duplicates on the **consumer** side (we will cover these next).
- For atomic writes across several partitions and topics, Kafka has **transactions** (next concept).

#### Retry settings

| Setting | Meaning |
|---|---|
| `retries` | Number of retries (practically unlimited by default now) |
| `delivery.timeout.ms` (default 2 min) | **Total time** allowed for a message, including all retries. This is the setting that really bounds retrying |
| `retry.backoff.ms` | Wait between retries |
| `request.timeout.ms` | How long to wait for one broker response |

### What goes in a message: size and format

| Topic | Guidance |
|---|---|
| **Message size** | Keep messages **small** (a few KB). The default broker limit is about **1 MB** (`message.max.bytes`). Large messages hurt batching and memory |
| **Large payloads** | Store the file in **object storage** (S3), and send a **reference** in the message (the "claim check" pattern) |
| **Format** | **JSON** is easy but bulky. **Avro or Protobuf** are compact, typed, and support **schema evolution** with a **Schema Registry** |
| **Schema changes** | Add **optional fields** with defaults (backward compatible). Don't rename or remove fields, and don't change types (Day 2: API versioning ideas) |
| **Event shape** | Include an **event ID**, **event type**, **timestamp**, and a **trace ID**, plus the business data. The event ID helps consumers **deduplicate** |
| **Keys** | Use a **stable business key** (order ID, user ID), and keep keys small |

**Example event:**

```
{
  "eventId": "9f2c-41ab",
  "eventType": "OrderPlaced",
  "occurredAt": "2026-10-09T10:00:00Z",
  "traceId": "a1b2c3",
  "data": { "orderId": 1001, "customerId": 42, "total": 499.0 }
}
```

### The consumer side of speed: fetch settings

| Setting | Meaning | Effect |
|---|---|---|
| `fetch.min.bytes` (default 1) | The broker waits until at least this much data is ready | Bigger values mean **fewer, larger fetches**, and higher throughput |
| `fetch.max.wait.ms` (default 500) | How long the broker waits to reach `fetch.min.bytes` | Bounds the added latency |
| `max.poll.records` (default 500) | Maximum records returned per `poll()` | Keep it small enough that a batch is processed **within** **`max.poll.interval.ms`** |
| `max.partition.fetch.bytes` | Maximum data per partition per fetch | Memory and throughput control |

**A common trap:** processing a poll batch takes longer than `max.poll.interval.ms` (5 minutes by default). Kafka thinks the consumer is **stuck**, removes it from the group, and **triggers a rebalance**. Fix this with a **smaller** **`max.poll.records`**, **faster processing**, or **handing slow work to another thread pool** (carefully, so offsets aren't committed early).

### A well-tuned setup in code

**Producer (throughput and safety):**

```
props.put("acks", "all");
props.put("enable.idempotence", "true");
props.put("compression.type", "lz4");
props.put("linger.ms", "10");
props.put("batch.size", "65536");            // 64 KB batches
props.put("delivery.timeout.ms", "120000");
```

**Consumer (safe, at-least-once):**

```
props.put("group.id", "email-service");
props.put("enable.auto.commit", "false");
props.put("auto.offset.reset", "earliest");
props.put("max.poll.records", "200");
props.put("partition.assignment.strategy",
          "org.apache.kafka.clients.consumer.CooperativeStickyAssignor");
```

### Monitoring: what to watch

| Metric | Why it matters |
|---|---|
| **Consumer lag** (messages behind) | The most important health signal for consumers |
| **Under-replicated partitions** | Followers are behind, which is a risk to durability |
| **ISR shrinks** | Brokers or networks are struggling |
| **Broker disk and network usage** | Capacity planning |
| **Request latency (produce and fetch)** | Overload or slow disks |
| **Producer error and retry rates** | Trouble reaching the brokers |
| **Rebalance frequency** | Unstable consumers |
| **Offline partitions** | Data **unavailable** (urgent) |

### Common mistakes

| Mistake | What goes wrong |
|---|---|
| **Too few partitions** | You can't add consumers later without changing the key mapping |
| **Hundreds of partitions "just in case"** | More files, memory, and slower failover |
| **A poor key** (a low-cardinality or skewed key) | One partition gets all the traffic (a hot partition, Day 5) |
| **`acks=1`** **for important data** | Messages can be lost on a leader failure |
| **Auto-commit with slow processing** | Messages lost or reprocessed unpredictably |
| **Giant messages** | Slow batches and memory pressure. Use a claim check |
| **No schema or version discipline** | Consumers break when a producer changes a field |
| **Ignoring lag** | The backlog grows silently until it becomes an incident |
| **A single slow message blocking a partition** | No processing past it (we cover this with retries and dead letter queues) |
| **Treating Kafka like a database** | It stores a log, not random-access queries (use it with a database) |

### Before/after: how an answer sounds

**Before**

> "Kafka is fast because it's a good message queue."

**After**

> "Kafka is fast because it only appends to partition logs, so disk writes are sequential. It leans on the operating system's page cache, so consumers that keep up read from memory, and it uses zero-copy to send data to the network. Producers batch and compress messages, and I'd set linger.ms to about 10 and use lz4, which raises throughput at the cost of a few milliseconds. I'd turn on idempotence, so retries can't create duplicates or reorder messages within a partition, and keep messages small, putting big payloads in S3 with a reference in the event."

### Remember this

- **Fast because:** sequential appends, **page cache**, **zero-copy**, **batching**, **compression**, and simple brokers.
- **Producer:** `send()` is async. Tune **`linger.ms`**, **`batch.size`**, and **`compression.type`** for throughput.
- **Idempotent producer** (PID plus sequence numbers) stops **retry duplicates and reordering** within a session. It does **not** remove consumer-side duplicates.
- Keep messages **small**, use **Avro or Protobuf with a Schema Registry**, and include an **event ID**.
- Watch **consumer lag**, **under-replicated partitions**, and **rebalances**.
- A consumer that takes too long between polls gets **kicked out**, so tune `max.poll.records`.

### Quick self-check

A producer retries a send after a timeout, and the topic now has the same event twice. Which setting prevents this, and what does it use under the hood?

*(Answer: **`enable.idempotence=true`.** The broker gives the producer a **producer ID**, and each message carries a **sequence number** per partition. The broker drops a retried message it has already written, so duplicates and reordering from retries don't happen (within one producer session).)*

### Concept 3 recap: Kafka Internals (all 4 parts)

| Part | Key point |
|---|---|
| 1. Topics, partitions, offsets | A topic is split into partitions (append-only logs). Offsets are per partition. The key picks the partition |
| 2. Consumer groups, commits | Each partition goes to one consumer in a group. Max parallelism equals partitions. Commit after processing for at-least-once |
| 3. Replication | RF 3, min ISR 2, acks=all. Only ISR members can lead. Unclean election off. KRaft replaces ZooKeeper |
| 4. Speed and producer | Sequential I/O, page cache, zero-copy, batching, compression. Idempotent producer stops retry duplicates. Keep messages small |

## Concept 4 (Part 1 of 2): Delivery Guarantees, At-Most-Once, At-Least-Once, and Exactly-Once

### The idea in one line

A **delivery guarantee** is a promise about **how many times a message gets processed** when things fail. There are three levels, and **the only practical default is at-least-once**, which means **duplicates will happen**.

### Why this is hard: you can't tell "lost" from "slow"

Networks and machines fail, and the sender often can't tell **what** failed.

```
Producer sends a message → waits for the acknowledgement → nothing comes back

Possibility A: the request was lost                  (the broker never saw it)
Possibility B: the broker wrote it, but the ack was lost   (the broker HAS it)

From the producer's side, A and B look identical.
```

So the producer has two choices:

- **Don't retry:** in case A, the message is **lost**.
- **Retry:** in case B, the message is **duplicated**.

**There is no third choice.** Every messaging system faces this trade-off, and the three guarantees are three ways of handling it.

### Where can things go wrong? Three hops

```
Producer ──(1)──→ Broker (stores) ──(2)──→ Consumer ──(3)──→ does the work + commits
    the offset
```

| Hop | Failure | Result |
|---|---|---|
| **1. Producer to broker** | The ack is lost, or the leader dies | Lost message, or a duplicate on retry |
| **2. Broker storage** | The leader dies before followers copy | A confirmed message is lost (with weak `acks`) |
| **3. Consumer processing and commit** | The consumer crashes between "do the work" and "commit the offset" | The work is done twice, or never |

### Guarantee 1: At-most-once

**Promise:** each message is processed **zero or one** times. It is **never duplicated**, but it **can be lost**.

#### How you get it

- **Producer:** `acks=0` (or `acks=1`), and **no retries**.
- **Consumer:** **commit the offset first**, then process.

```
consumer.commitSync();     // 1. "I'm done with these"
process(records);          // 2. then do the work
```

#### What happens on a crash

```
Consumer commits offset 110, then crashes while processing message 105

After restart: it resumes at 110 → messages 105 to 109 are NEVER processed (lost)
```

#### When it is acceptable

| Good for | Why |
|---|---|
| **Metrics and telemetry** | Losing a data point now and then doesn't matter |
| **Click streams, logs** | Statistical accuracy is enough |
| **Real-time sensor readings** | The next reading replaces the lost one |

**Never use it for** orders, payments, inventory, or anything where a lost message means a **real-world loss**.

### Guarantee 2: At-least-once

**Promise:** each message is processed **one or more** times. It is **never lost**, but it **can be duplicated**.

#### How you get it

- **Producer:** `acks=all`, with **retries**.
- **Consumer:** **process first**, then **commit the offset**.

```
process(records);          // 1. do the work first
consumer.commitSync();     // 2. then say "I'm done"
```

#### What happens on a crash

```
Consumer processed messages 100 to 104, but crashed BEFORE the commit (the last
    commit was 100)

After restart: it resumes at 100 → messages 100 to 104 are processed AGAIN
    (duplicates)
```

#### Where duplicates come from

| Source | Example |
|---|---|
| **Producer retry** | The ack was lost, so the producer sent the message again (an idempotent producer prevents this one) |
| **Consumer crash before commit** | The work was done, but the bookmark wasn't saved |
| **Rebalance** | A partition moves to another consumer, which restarts from the last committed offset |
| **Slow processing** | The consumer is kicked out for taking too long, and another takes over the same messages |
| **The same event published twice by the app** | A bug or a retry in your own code |
| **Replays on purpose** | Resetting offsets to reprocess history |

#### Why this is the default

Losing messages is usually **worse** than processing one twice. So most systems choose **at-least-once**, and **make duplicates harmless** (Part 2).

### Guarantee 3: Exactly-once

**Promise:** each message has its **effect applied exactly one time**. No loss, and no duplicates.

#### The honest truth

**True exactly-once delivery over an unreliable network is impossible** (the lost-or-slow problem above). What systems really offer is:

> **Effectively-once = at-least-once delivery + idempotent (or transactional) processing.**

The message may be **delivered** more than once, but its **effect** happens **once**.

```
Delivered twice  →  Processed twice?  →  NO: the second time is detected and ignored
                                          Result: the effect happened exactly once
```

#### The two ways to achieve it

| Way | How it works |
|---|---|
| **Idempotent processing** (the general answer) | Make the consumer's action safe to repeat: dedup by event ID, use upserts, conditional updates, or unique constraints (Part 2) |
| **Transactions** (Kafka-to-Kafka only) | Kafka writes the output messages **and** the input offset commit **atomically**, so a read-process-write loop has no duplicates or loss (Part 2) |

#### What Kafka's "exactly-once" does and does not cover

| Covered | Not covered |
|---|---|
| **Producer retries** (idempotent producer): no duplicates in the log | An **email** sent by the consumer |
| **Read from Kafka, process, write to Kafka** in one atomic step | A **database write** or a **call to another service**, unless you make it idempotent |
|   | A **payment API** call |

**The key warning:** Kafka's exactly-once does not reach **outside Kafka**. The moment your consumer calls an external system, **you** must make that action idempotent.

### A side-effect example: why duplicates hurt

A consumer reads `OrderPlaced` and does three things:

```
1. Charge the card          ← a real-world effect
2. Send a confirmation email
3. Update the database
```

**With at-least-once, the message is redelivered after a crash:**

```
Run 1:  charge ✔   email ✔   database ✔   → crash BEFORE the offset commit
Run 2:  charge ✔   email ✔   database ✔   → the customer is charged and emailed
    TWICE
```

**What each guarantee would have done:**

- **At-most-once:** (commit first) the crash would lose the message, and the customer might **never be charged or emailed**.
- **At-least-once:** the customer is **charged twice**, unless we handle duplicates.
- **Effectively-once:** the second run **detects** "already processed," and does nothing.

### Comparing the three

|   | At-most-once | At-least-once | Effectively-once |
|---|---|---|---|
| **Messages lost?** | **Possible** | No | No |
| **Duplicates?** | No | **Possible** | Delivered twice, but the effect applies once |
| **Producer setting** | `acks=0` or `1`, no retries | `acks=all` plus retries | `acks=all`, idempotence on, plus transactions where useful |
| **Consumer commit** | **Before** processing | **After** processing | After processing, and processing is **idempotent** |
| **Complexity** | Lowest | Low | **Highest** (you must design for it) |
| **Speed** | Fastest | Fast | Slightly slower |
| **Typical use** | Metrics, logs, clicks | Most business events | Payments, orders, inventory, billing |

### How to choose

| Situation | Choice |
|---|---|
| Losing a few messages is harmless, and speed matters most | **At-most-once** |
| Losing a message is **not** acceptable | **At-least-once**, **plus** idempotent consumers |
| The effect is **money, stock, or a notification the user would notice twice** | **Effectively-once** (idempotency keys, dedup, or transactions) |
| A pure **Kafka to Kafka** pipeline (filter, enrich, aggregate) | **Kafka transactions** (exactly-once semantics) |
| Writing to a **database** from a consumer | At-least-once, plus an **upsert or a unique key** |
| Calling an **external API** | At-least-once, plus an **idempotency key** (Day 2) |

**The rule of thumb:** **choose at-least-once, and design consumers so that duplicates are harmless.** That is the safest and most common answer.

### Before/after: how an answer sounds

**Before**

> "We'll use exactly-once delivery so there are no duplicates."

**After**

> "Exactly-once delivery isn't really possible over an unreliable network, because a producer can't tell a lost request from a lost ack. So I'd run at-least-once, with acks=all, idempotent producers, and offsets committed only after processing, which means no loss but possible duplicates. Then I'd make the consumers idempotent, so a redelivered message has no extra effect. That gives effectively-once processing, and it also covers the duplicates that producer idempotence can't."

### Remember this

- **You can't tell "lost" from "slow"**, so you must choose between **possible loss** and **possible duplicates**.
- **At-most-once:** commit **before** processing. **Can lose**, never duplicates. For metrics and logs.
- **At-least-once:** commit **after** processing. **Never loses**, but **duplicates happen**. The usual default.
- **Exactly-once** really means **effectively-once**: **at-least-once plus idempotent processing**. Kafka's own exactly-once covers **Kafka to Kafka** only.
- **Duplicates come from** producer retries, consumer crashes before commit, rebalances, slow consumers, and replays.
- **Every external side-effect** (email, card charge, API call) needs its **own** idempotency protection.

### Quick self-check

A consumer reads an `OrderPlaced` message, charges the card, and crashes **before committing the offset**. What happens on restart, and what delivery guarantee is this?

*(Answer: The consumer **restarts from the last committed offset** and reads the same message again, so it **charges the card a second time** unless the charge is idempotent. This is **at-least-once** delivery: nothing is lost, but duplicates happen, so the consumer must be made idempotent.)*

## Concept 4 (Part 2 of 2): Making Consumers Idempotent, the Outbox Pattern, and Kafka Transactions

### The idea in one line

Duplicates **will** happen with at-least-once delivery. So the real job is to make processing **idempotent**: handling the same message **twice has the same effect as handling it once**.

### Technique 1: Prefer naturally idempotent operations

| Not idempotent (a repeat changes the result) | Idempotent (a repeat is harmless) |
|---|---|
| `balance = balance + 100` | `balance = 500` (set to a known value) |
| `INSERT INTO orders ...` (a second row) | `INSERT ... ON CONFLICT DO NOTHING` |
| `stock = stock - 1` | `UPDATE ... SET status = 'SHIPPED'` |
| "Append this item to the list" | "Put this item at key X" |

**Design events so they carry the final state**, not only a change.

**Before (an increment event):** `{ "type": "PointsAdded", "points": 10 }`. A duplicate adds 10 twice.

**After (a state event):** `{ "type": "PointsBalanceSet", "userId": 42, "balance": 350 }`. A duplicate sets 350 again, which is harmless.

(State events can arrive out of order, so keep a **version or timestamp** and ignore older ones.)

### Technique 2: A dedup table (the general-purpose answer)

Give every event a **unique event ID** (created **once**, when the event is first made). The consumer records each processed ID, and **skips** repeats.

```
CREATE TABLE processed_events (
  event_id     VARCHAR(64) PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**The crucial rule: do the dedup insert and the business effect in the same database transaction.**

```
@Transactional
public void handle(OrderPlaced event) {
    try {
        processedRepo.insert(event.eventId());     // unique constraint
    } catch (DuplicateKeyException e) {
        return;                                    // already handled: skip
    }
    inventoryRepo.reserve(event.orderId(), event.items());   // the real effect
}   // both commit together, or both roll back
```

**Why the same transaction matters:**

- If the effect **fails**, the dedup row **rolls back**, so a retry can try again.
- If the app **crashes** after commit but before the offset commit, the redelivered message hits the **unique constraint** and is skipped.
- No window exists where "marked as done" and "actually done" disagree.

**Housekeeping:**

- Keep IDs **at least as long as a duplicate could appear** (longer than topic retention, plus a safety margin), then **purge old rows**.
- Index on `event_id` only. Writes are cheap.

#### A lighter version: Redis

`SET dedup:{eventId} 1 NX EX 86400` is fast, but it is **not atomic with your database write**:

- Set it **before** the work, and a crash loses the message (the retry sees "done").
- Set it **after**, and a crash allows a duplicate.

So use Redis dedup for **low-stakes** work, and a **same-transaction table** for money and inventory.

### Technique 3: Unique business keys and upserts

Often the business data already has a natural unique key.

```
-- one payment per order, however many times we see the event
INSERT INTO payments (order_id, amount, status)
VALUES (1001, 499.00, 'CAPTURED')
ON CONFLICT (order_id) DO NOTHING;
```

The **unique constraint is the dedup**. No extra table is needed.

### Technique 4: Conditional updates and state machines

Only apply a change if the record is in the **expected state**.

```
UPDATE orders
SET status = 'PAID'
WHERE id = 1001 AND status = 'PENDING';     -- returns 0 rows on a duplicate
```

- If **0 rows** change, the event was a duplicate (or out of order), so skip it.
- Add a **version column** (optimistic locking, Day 3) to also reject **stale** events.

### Technique 5: Idempotency keys for external calls

For a **payment provider**, an **email API**, or another service, pass a **stable key** derived from the event.

```
paymentApi.charge(order.total(), "Idempotency-Key: " + event.eventId());
```

The provider **remembers the key**, and returns the **same result** for a repeat (Day 2: idempotency). If the provider has **no** such feature, record your own **"intent"** first:

```
1. INSERT email_log (event_id UNIQUE, status 'PENDING')   -- claims the work
2. send the email
3. UPDATE email_log SET status 'SENT'
```

A crash between steps 2 and 3 can still resend **one** email, so this reduces duplicates but can't fully remove them. For emails, accept that, or use a provider with idempotency.

### Technique 6: Store the offset with the result (a database sink)

When writing results to a **database**, save the **offset in the same transaction**, and on startup **seek to the stored offset**, instead of using Kafka's commit.

```
@Transactional
void process(ConsumerRecord<String,String> r) {
    resultRepo.save(compute(r));
    offsetRepo.save(r.topic(), r.partition(), r.offset() + 1);   // same transaction
}
// on (re)start / rebalance:  consumer.seek(partition, offsetRepo.get(partition));
```

Result and bookmark are **atomic**, so there are **no duplicates and no loss** for that database.

### Choosing the event ID (an important detail)

| Good | Bad |
|---|---|
| An ID created **once**, when the business event happens, and **stored** with it (via the outbox) | An ID generated **each time** you send (a retry gets a different ID, so dedup fails) |
| A **natural key** such as `orderId + eventType` | A Kafka **offset** as the only ID (a re-published message gets a new offset) |
| A UUID or ULID carried in the message **body or header** | Relying on the timestamp |

### The producer side: the dual-write problem and the outbox pattern

#### The problem

The Order service must **save the order** and **publish** **`OrderPlaced`**. These are **two different systems**, and there is **no shared transaction**.

```
1. Save order to the database   ✔
2. Publish to Kafka             ✖ (crash or error)   → the order exists, but nobody
    hears about it
```

Reverse the order, and you may publish an event for an order that **never saved**.

#### The fix: the transactional outbox

Write the event to an **outbox table in the same database transaction** as the business data. A separate **relay** publishes it later.

```
@Transactional
public void placeOrder(Order order) {
    orderRepo.save(order);
    outboxRepo.save(new OutboxEvent(
        UUID.randomUUID().toString(),       // event ID, created ONCE
        "order-events",                     // topic
        order.getId().toString(),           // key
        toJson(new OrderPlaced(order))));
}   // order and outbox row commit together, or neither does
```

```
Database:  orders table + outbox table   (one atomic commit)
                           │
          relay (a poller, or CDC with Debezium)
                           │
                           ▼
                        Kafka  ──→ consumers (dedup by event ID)
```

| Relay type | How it works | Notes |
|---|---|---|
| **Polling** | A job selects unsent rows, publishes, then marks them sent | Simple. Adds some delay and database load |
| **CDC (Debezium)** | Reads the database's **change log** and publishes outbox rows | Lower latency, and no polling. More infrastructure |

The relay gives **at-least-once publishing** (it may publish twice after a crash), so **consumers still dedup by event ID**. The outbox guarantees **nothing is ever forgotten**.

### Kafka transactions: exactly-once inside Kafka

For a **read, process, write** loop that stays **within Kafka**, Kafka can make the **output messages and the input offset commit atomic**.

```
consume from topic A  →  transform  →  produce to topic B   (and commit A's offset)
                         all of it commits as ONE transaction, or none of it
```

#### How to use it (plain Java client)

```
props.put("transactional.id", "payment-enricher-1");    // stable per instance
props.put("enable.idempotence", "true");

producer.initTransactions();
while (true) {
    ConsumerRecords<String,String> records = consumer.poll(Duration.ofMillis(500));
    producer.beginTransaction();
    try {
        for (ConsumerRecord<String,String> r : records) {
            producer.send(new ProducerRecord<>("enriched-payments", r.key(),
                enrich(r.value())));
        }
        producer.sendOffsetsToTransaction(currentOffsets(records),
            consumer.groupMetadata());
        producer.commitTransaction();                    // output AND offsets
            commit together
    } catch (Exception e) {
        producer.abortTransaction();                     // nothing becomes visible
    }
}
```

Downstream consumers set:

```
isolation.level=read_committed       // ignore messages from aborted or open
    transactions
```

#### What it provides

| Feature | Meaning |
|---|---|
| **Atomic multi-partition writes** | Messages across several topics and partitions appear **all or nothing** |
| **Atomic offset commit** | The input position moves **only if** the output was written |
| **Zombie fencing** | A stale instance with the same `transactional.id` is **fenced out** by an epoch number, so it can't write |
| **`read_committed`** | Consumers don't see aborted data |

**Kafka Streams** wraps all of this: `processing.guarantee=exactly_once_v2`.

**Spring Kafka:** set `transactionIdPrefix`, and use `KafkaTransactionManager`.

#### Limits (be honest in the interview)

| Limit | Meaning |
|---|---|
| **Kafka to Kafka only** | A database write, an email, or an API call **is not part of the transaction** |
| **Some overhead** | Extra coordination and latency per batch (modest, and larger batches help) |
| **`read_committed`** **adds delay** | Consumers wait for open transactions to finish |
| **More operational care** | Stable transactional IDs, and timeouts for stuck transactions |

**So:** use **Kafka transactions** for **stream processing pipelines**, and **idempotent consumers** for everything that touches the outside world.

### Putting it all together: the safe recipe

```
PRODUCER SIDE   outbox table in the same DB transaction  →  relay (poller or CDC)  →
    Kafka
                acks=all, idempotence on, min.insync.replicas=2

CONSUMER SIDE   enable.auto.commit=false, commit AFTER processing   (at-least-once)
                dedup by eventId in the SAME DB transaction as the effect
                external calls carry an idempotency key from the event

STREAM JOBS     Kafka transactions (exactly_once_v2) for Kafka-to-Kafka steps
```

Result: **no lost events, and no duplicate effects**.

### Which technique for which job

| Job | Technique |
|---|---|
| Update a status or set a value | **Naturally idempotent** write, or a **conditional update** |
| Insert a record with a natural key | **Upsert** (`ON CONFLICT`) or a **unique constraint** |
| Money, inventory, anything critical | **Dedup table in the same transaction**, plus conditional updates |
| Charge a card, call an external API | **Idempotency key** from the event ID |
| Save to a DB **and** publish an event | **Outbox** |
| Kafka-in, Kafka-out pipeline | **Kafka transactions** |
| Low-stakes counts and metrics | **Accept duplicates**, or Redis dedup |
| Writing results to a database sink | **Offset stored with the result** |

### Common mistakes

| Mistake | What goes wrong |
|---|---|
| **Dedup row and business effect in different transactions** | A crash between them causes a lost or duplicate effect |
| **A new event ID on every retry** | Dedup never matches |
| **Marking "processed" before the work** | A crash loses the message |
| **Believing "exactly-once" covers the database or APIs** | Duplicate charges and emails |
| **Dual writes** (database, then Kafka) | Lost or phantom events. Use the outbox |
| **Never purging the dedup table** | It grows without limit |
| **Dedup window shorter than the redelivery window** | A late replay slips through |
| **Increment-style events with no protection** | Counters drift |

### Before/after: how an answer sounds

**Before**

> "We'll enable exactly-once in Kafka, so duplicates won't be a problem."

**After**

> "Kafka's exactly-once only covers Kafka-to-Kafka work, so for the order consumer I'd run at-least-once and make the handler idempotent. Each event carries an event ID created once through an outbox table, so the order save and the event publish are atomic. The consumer inserts that ID into a processed-events table in the same database transaction as the inventory update, so a redelivered message hits the unique constraint and is skipped. The card charge uses the event ID as the provider's idempotency key, and offsets are committed only after processing. The Kafka-to-Kafka enrichment job uses Kafka transactions."

### Remember this

- **Make processing idempotent.** That is how you turn **at-least-once** into **effectively-once**.
- Tools: **naturally idempotent writes, dedup table (same transaction), upserts and unique keys, conditional updates, idempotency keys for external calls, and offsets stored with results**.
- **Event ID created once**, and carried with the event.
- **Outbox pattern** fixes the **dual-write** problem: the event is saved in the **same transaction** as the data, and a relay publishes it (at-least-once).
- **Kafka transactions** give atomic **consume, process, produce** inside Kafka (`read_committed` on consumers). They **don't** cover databases, emails, or APIs.

### Quick self-check

Your consumer updates the database and then crashes before committing its Kafka offset. On restart, the same message arrives again. What stops the database from being updated twice?

*(Answer: A **dedup check in the same transaction as the update**. The event ID was saved in a `processed_events` table (with a unique constraint) together with the update, so the redelivered message hits the **unique constraint** and is skipped. A **conditional update** (`WHERE status = 'PENDING'`) or an **upsert** works the same way.)*

### Concept 4 recap: Delivery Guarantees (both parts)

| Part | Key point |
|---|---|
| 1. The three guarantees | At-most-once (commit first, can lose), at-least-once (commit after, can duplicate), and "exactly-once" really means at-least-once plus idempotent effects |
| 2. Making it safe | Dedup by event ID in the same transaction, upserts, conditional updates, idempotency keys, the outbox for publishing, and Kafka transactions for Kafka-to-Kafka steps |

## Concept 5: Ordering (Why It Only Holds Within a Partition, and How to Choose a Partition Key)

### The idea in one line

Kafka guarantees order **only inside one partition**. There is **no order across partitions**. So you get the order you need by making sure **related messages share a partition**, which you control with the **message key**.

### Why order matters

```
Events for order 1001:   OrderPlaced → OrderPaid → OrderShipped → OrderDelivered
```

If a consumer sees them as `OrderShipped → OrderPlaced → OrderPaid`, it may:

- Mark a shipped order as "placed" again.
- Reject a payment for an order it doesn't know about yet.
- Send the "delivered" email **before** the "placed" email.

So order is often a **correctness** requirement, not a nicety.

### The rule: order only exists within a partition

```
Partition 0:  [ A1 | A2 | A3 ]       ← A1 is always read before A2, then A3
Partition 1:  [ B1 | B2 ]            ← B1 before B2
Partition 2:  [ C1 | C2 | C3 | C4 ]

Across partitions:  NO guarantee.  A2 might be read before, after, or at the same
    time as B1.
```

**Why?** Different partitions live on different brokers and are read by different consumers **in parallel**. Forcing a global order would force them to **wait for each other**, which would destroy the throughput that partitions give us.

| Scope | Ordered? |
|---|---|
| **Within one partition** | **Yes**, strictly (by offset) |
| **Across partitions of one topic** | **No** |
| **Across different topics** | **No** |
| **Across different consumer groups** | Each group sees each partition in order, but groups run independently |

### How to get the order you need: the message key

The producer picks the partition with `hash(key) % number_of_partitions`, so **the same key always lands in the same partition**.

```
key = "order-1001"  →  partition 2   (OrderPlaced, OrderPaid, OrderShipped, all in
    order)
key = "order-1002"  →  partition 0
key = "order-1003"  →  partition 1
```

**So the design rule is:**

> **Use as the key the thing whose events must stay in order.**

You don't need all events in order. You need events **per order**, **per user**, **per account**, **per device**. That is a much weaker requirement, and partitions can provide it.

#### In code

```
// Same key → same partition → same order
kafkaTemplate.send("order-events", order.getId().toString(), event);
```

### Choosing the key: examples

| Use case | Key | Why |
|---|---|---|
| Order lifecycle (placed, paid, shipped) | `orderId` | Each order's events stay in order |
| Account balance changes (deposit, withdraw) | `accountId` | A withdraw must not be processed before the deposit that funds it |
| User profile updates | `userId` | The latest change wins, in order |
| Chat messages | `conversationId` | Messages in a conversation stay in order |
| IoT readings | `deviceId` | Each device's readings in sequence |
| Inventory changes for a product | `productId` | Stock updates apply in order |
| Change data capture from a table | The **row's primary key** | Updates to one row stay in order |

**Choose the smallest entity that needs ordering.** A smaller key means **more distinct keys, so better spread** across partitions.

### The key trade-off: ordering vs parallelism (and hot partitions)

Every key is tied to **one** partition, and one partition is read by **one** consumer in a group. So **everything for one key is processed sequentially**.

| Choice | Ordering | Parallelism |
|---|---|---|
| **Fine-grained key** (`orderId`) | Per order | **High** (millions of keys spread over all partitions) |
| **Coarse key** (`country`) | Per country | **Low** (a few partitions do all the work) |
| **One key for everything** | Total order | **None** (one partition, one consumer) |
| **No key** | None | Highest |

#### The hot partition problem (Day 5, again)

A **skewed key** overloads one partition.

```
Key = customerId, and one giant business customer sends 40% of all events
→ one partition receives 40% of the traffic, and its single consumer can't keep up
→ consumer lag grows on that partition only
```

**Fixes (from Day 5):**

- Choose a **finer key** (`orderId` instead of `customerId`), if the ordering need allows.
- **Salt** the key for a hot customer (`customerId + "#" + (n % 4)`), accepting that order is now **per salt bucket**, not per customer.
- Give the hot customer **its own topic** (a dedicated topic with more partitions).
- **Speed up the consumer** for that partition (below).

### Do you really need a total order?

Often someone says "everything must be in order." Ask: **in order relative to what?**

| Claim | Usually the real need |
|---|---|
| "All events must be in order" | "Events **for the same order** must be in order" |
| "All transactions in order" | "Transactions **on the same account** in order" |
| "We need global ordering" | Rarely true. Global order **cannot scale**, so challenge it |

**If you truly need a global order:**

- Use **one partition** (a topic with 1 partition). Throughput is capped at **one broker and one consumer**.
- Or add a **sequence number or timestamp** and **sort at the consumer** (with a small window and buffering).
- Or use a system built for it (a single-leader database log).

Say this in the interview: "Total order doesn't scale, so I'd order **per entity** with a partition key."

### What can break order (even with a good key)

#### 1. Producer retries with many requests in flight

```
Batch A (m1, m2) fails and is retried. Batch B (m3, m4) succeeds meanwhile.
Result in the partition:  m3, m4, m1, m2   ← reordered
```

**Fix:** `enable.idempotence=true` (with `max.in.flight.requests.per.connection ≤ 5`). The broker uses sequence numbers to keep the original order (Part 4 of Concept 3).

#### 2. Processing a partition's messages in parallel threads

```
Consumer receives order 1001's events: E1, E2, E3
It hands them to a thread pool → E3 finishes before E1
```

**Fix:** process messages of **one partition (or one key)** **sequentially**. If you need more parallelism, **hand off by key**: send all events with the same key to the **same worker thread**, as in the example below.

```
// one single-threaded queue per worker; the key chooses the worker
int worker = Math.floorMod(record.key().hashCode(), workers.length);
workers[worker].submit(() -> handle(record));
```

Be careful with **offset commits** when you do this: only commit up to the **lowest offset that has finished** in each partition, not the highest.

#### 3. Retry topics and dead letter queues

When a message fails, and you republish it to a **retry topic** to try later, **later messages for the same key may be processed first**.

```
E1 fails → goes to the retry topic.   E2 (same order) is processed now.   Later, E1
    is retried.
Result: E2 before E1. Order is broken for that key.
```

**Fixes:** block the partition while retrying (simple, but it **delays everything behind it**, the head-of-line problem), or design events so that **out-of-order handling is safe** (below). We cover this in the next concept.

#### 4. Changing the number of partitions

`hash(key) % N` changes when N changes, so a key can **move to another partition**.

```
Before: key 1001 → partition 2.   After going from 6 to 12 partitions: key 1001 →
    partition 8.
Old events are in partition 2, new events are in partition 8 → they may be read out
    of order.
```

**Fix:** treat a partition count change as a **planned migration** (drain the old events first, or create a new topic and migrate).

#### 5. Rebalances

After a rebalance, a partition moves to **another consumer**, which resumes from the last committed offset. The **order within the partition is kept**, but there may be **duplicates** (an idempotency issue, not an ordering one).

#### 6. Multiple topics for one entity

```
Topic "order-created"   and   Topic "order-paid"
```

There is **no order between topics**. If order 1001's "paid" arrives before its "created," that is normal.

**Fix:** put related events into **one topic** (with the order ID as the key), or use **event types** inside one topic.

#### 7. Multiple producers for the same key

Two services write events for the same order. Kafka orders them **by arrival**, which may not match **real-world** order (service B's event arrives before service A's even though A happened first).

**Fix:** let **one service** own each entity's events (the owner publishes), or add **version numbers** (below).

#### 8. Clock differences

Timestamps from different machines are not perfectly aligned, so **don't rely on timestamps to order events** from different producers.

### Making consumers robust to disorder

Even with careful design, sometimes events arrive out of order (retries, replays, several producers). Make consumers **tolerate it**.

#### Technique 1: Version numbers (or sequence numbers) on the entity

Each event carries a **version** (or sequence) for that entity.

```
{ "orderId": 1001, "version": 3, "status": "SHIPPED" }
```

The consumer applies an event **only if it is newer** than what it has.

```
UPDATE orders
SET status = 'SHIPPED', version = 3
WHERE id = 1001 AND version < 3;       -- ignores older or duplicate events
```

- An **old** event (version 2) arriving late is **ignored**.
- A **duplicate** (version 3 again) is ignored too.
- This is **optimistic locking** from Day 3, used as an ordering guard.

#### Technique 2: A state machine

Only allow **valid transitions**.

```
PLACED → PAID → SHIPPED → DELIVERED
```

- `SHIPPED` arriving for an order still in `PLACED` is **out of order**. Park it, or ask for a retry in a moment.
- `PAID` after `SHIPPED` is stale, so skip it.

#### Technique 3: Buffer and reorder within a small window

Hold events for a short time (a few seconds), **sort by sequence number**, then process. Stream processors like **Flink** and **Kafka Streams** do this with **event time and watermarks**. It costs **latency and memory**.

#### Technique 4: Send full state, not just changes

An event that carries the **whole current state** (with a version) means the **latest event alone is enough**, even if earlier ones were missed or came late.

(Compacted topics keep exactly this: the **latest value per key**.)

### Event time vs processing time

|   | Meaning | Use |
|---|---|---|
| **Event time** | When it **happened** (a timestamp in the event) | Correct business logic, windows, and ordering decisions |
| **Processing time** | When your consumer **handled** it | Simple, but wrong after delays or replays |
| **Ingestion (log append) time** | When the broker **stored** it | A reasonable tiebreaker |

Late events are normal, so aggregations (counts per minute) need **event time** and an allowed lateness.

### Putting it together: the order-events design

```
Topic:       order-events, 12 partitions, RF 3
Key:         orderId                      → all events of one order are in one
    partition, in order
Producer:    acks=all, idempotence on      → retries can't reorder or duplicate
Consumer:    one thread per partition, handing off by key if scaled up
Handler:     idempotent, and version-checked  (UPDATE ... WHERE version < ?)
Retries:     the order's partition is retried in place (or events stay safe to apply
    out of order)
```

Result: **per-order ordering**, plenty of **parallelism across orders**, and **resilience** to the rare disorder.

### Ordering in other brokers (a quick comparison)

| Broker | Ordering |
|---|---|
| **Kafka / Pulsar (key-shared) / Kinesis** | Per partition (or per key) |
| **SQS Standard** | **Best-effort only**, no guarantee |
| **SQS FIFO** | Strict order **per message group ID** (like a key), with limited throughput |
| **RabbitMQ** | Per queue, but **competing consumers** and redelivery can reorder |

The idea is the same everywhere: **order per group or key**, never global at scale.

### Common mistakes

| Mistake | What goes wrong |
|---|---|
| **No key** when order matters | Events for one entity scatter across partitions |
| **A low-cardinality or skewed key** | A hot partition and lag |
| **Thread pool per message** | The order inside a partition is lost |
| **Retry topics for ordered data, without thinking** | A retried event is applied after later ones |
| **Adding partitions to a live ordered topic** | Keys move, so old and new events are read out of order |
| **Ordering by timestamp across producers** | Clock skew causes errors |
| **Expecting order across topics** | There is none |
| **Demanding a global order** | A single-partition bottleneck |
| **No version or sequence in events** | The consumer can't detect stale or duplicate events |

### Before/after: how an answer sounds

**Before**

> "Kafka keeps messages in order, so we don't need to worry about it."

**After**

> "Kafka only guarantees order within a partition, so I'd key order events by order ID. All events for one order go to the same partition and stay in sequence, while different orders spread across partitions for throughput. The producer is idempotent so retries can't reorder, and each partition is processed sequentially, handing off by key if we need more threads. Events carry a version number, and the consumer only applies an update when the version is higher, so a late or duplicate event is ignored. I'd avoid a global order, because it would force a single partition."

### Remember this

- **Order exists only within a partition.** Not across partitions, topics, or different groups.
- The **key** decides the partition. **Same key means same partition and same order.**
- **Key = the entity whose events must be ordered** (order, account, user, device), and keep it **fine-grained** for spread.
- **Total order doesn't scale.** Ask "in order relative to what?"
- **Ordering can break from:** non-idempotent producer retries, **parallel threads**, **retry topics**, **changing partition count**, several topics, several producers, and clock skew.
- **Defend with** idempotent producers, sequential-per-key processing, **version numbers**, state machines, or full-state events.

### Quick self-check

You key the events by `customerId`, and one very large customer produces 40% of all events. What problem does this cause, and what are two fixes?

*(Answer: A **hot partition**: that customer's partition (and its single consumer) is overloaded, and **lag** builds up there. Fixes: use a **finer key** such as `orderId` (if the ordering needed is per order), or **salt the key** for that customer (accepting order only within each salt bucket), or give that customer a **dedicated topic** with more partitions.)*

## Concept 6 (Part 1 of 2): Failure Handling, Types of Failure and Retries

### The idea in one line

Processing a message **will sometimes fail**. The skill is to tell **temporary failures** (worth retrying) from **permanent ones** (never going to work), and to retry **without blocking everything else or hammering a sick system**.

### What goes wrong in real consumers

| Failure | Example | Will a retry help? |
|---|---|---|
| **Temporary (transient)** | Database timeout, a downstream service returns 503, a network blip, a lock timeout | **Yes**, usually within seconds |
| **Dependency is down for a while** | Payment provider outage for 10 minutes | **Yes, but later**, not instantly |
| **Missing related data (disorder)** | `OrderPaid` arrives before `OrderPlaced` has been processed | **Yes**, after the other event is handled |
| **Permanent (poison)** | Malformed JSON, a missing mandatory field, an unknown event version, a business rule violation | **No.** It will fail every time |
| **A bug in your code** | A `NullPointerException` on a certain input | **No** (until you deploy a fix) |

**The key question for every failure:** "Is this going to fix itself?"

- **Yes:** retry (with care).
- **No:** don't retry forever. Move it aside (a dead letter queue, Part 2).

### What Kafka does by default (a trap)

Kafka itself doesn't know your processing failed. **You** decide what happens.

**Plain consumer:** if you catch an error and simply continue the loop, the consumer's **position moves on**, and the message is **skipped**, even though you never committed.

```
poll() returns messages 100 to 109
message 104 throws an exception → you log it and carry on
poll() returns 110 onwards       ← message 104 is silently lost (the position moved
    ahead)
```

To really retry, you must **seek back** to that offset, or **let the consumer crash** so it restarts from the committed offset.

**Spring Kafka:** the default error handler retries a record a **few times, quickly, with no wait**, and then **logs and skips it**. Unless you configure a **recoverer** (such as a dead letter publisher), a bad message is **lost with just a log line**.

**Lesson:** the default is often "retry instantly a few times, then drop." Decide your policy **deliberately**.

### Strategy 1: Retry in place (blocking retries)

The consumer **retries the same message**, waiting a bit between attempts, and does **not** move on until it succeeds or gives up.

```
message 104 fails → wait 1 s → try again → wait 2 s → try again → wait 4 s → try
    again → give up (Part 2)
```

#### In Spring Kafka

```
@Bean
public DefaultErrorHandler errorHandler() {
    ExponentialBackOffWithMaxRetries backoff = new
        ExponentialBackOffWithMaxRetries(4);
    backoff.setInitialInterval(1_000);     // 1 second
    backoff.setMultiplier(2.0);            // 1 s, 2 s, 4 s, 8 s
    backoff.setMaxInterval(10_000);        // never wait more than 10 s

    DefaultErrorHandler handler = new DefaultErrorHandler(backoff);
    // don't retry errors that can never succeed
    handler.addNotRetryableExceptions(
        DeserializationException.class, IllegalArgumentException.class);
    return handler;
}
```

#### Pros and cons

| Pros | Cons |
|---|---|
| **Keeps order.** Messages behind it wait their turn | **Head-of-line blocking:** one failing message **stops the whole partition** |
| **Simple**, with no extra topics | A long retry can exceed `max.poll.interval.ms` (5 minutes), so the consumer is **kicked out** and a **rebalance** begins |
| Good for **short, transient** failures | If a dependency is down for 10 minutes, the partition is **stuck for 10 minutes** |
|   | Every attempt is a duplicate delivery, so the handler must be **idempotent** |

**Rule:** keep in-place retries **short** (seconds, a handful of attempts), and well under `max.poll.interval.ms`.

### Backoff: how to wait

| Style | Example waits | Notes |
|---|---|---|
| **Fixed** | 5 s, 5 s, 5 s | Simple, but can synchronise many clients |
| **Exponential** | 1 s, 2 s, 4 s, 8 s | Gives a struggling system **more room each time** |
| **Exponential with jitter** | 1.2 s, 1.9 s, 4.3 s, 7.1 s | **Best.** A random amount is added, so many consumers don't retry at the **same instant** |

```
long wait = Math.min(maxWait, base * (1L << attempt));       // exponential, capped
wait = wait / 2 + ThreadLocalRandom.current().nextLong(wait / 2);   // add jitter
```

### The retry storm (and why you must be gentle)

A downstream service is **already struggling**, and your consumers (many instances, many partitions) all **retry at once, over and over**.

```
Service is slow → 500 consumer threads retry every second → even more load → it
    falls over completely
```

**Defences:**

| Defence | How it helps |
|---|---|
| **Exponential backoff with jitter** | Spreads retries out, and reduces pressure over time |
| **Limit attempts** | Don't retry forever |
| **Circuit breaker** (Resilience4j) | After repeated failures, **stop calling** the service for a while |
| **Pause the consumer** (`consumer.pause()`, or the Spring container's pause) | Stop **fetching** while the dependency is down, then **resume**. Messages wait safely in Kafka |
| **Rate limit** your own calls | Protects the dependency |
| **Bulkheads** | One bad dependency can't use up all your threads |

**The best answer for a long outage:** **pause consumption** (the messages stay safely in Kafka, costing nothing) instead of draining the topic into retry topics or a dead letter queue.

### Strategy 2: Retry topics (non-blocking retries)

Instead of blocking the partition, **move the failed message to a retry topic** with a **delay**, and carry on with the next messages.

```
order-events ──fails──→ order-events-retry-1 (delay 1 min) ──fails──→
    order-events-retry-2 (delay 10 min)
                                                                           │ fails again
                                                                           ▼
                                                                 order-events-dlt (dead letter topic)
```

**How the delay works:** the retry consumer sees a message, checks **"is it old enough yet?"** (using the timestamp or a header), and if not, **pauses** that partition until it is.

#### In Spring Kafka (@RetryableTopic)

```
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 1_000, multiplier = 3.0, maxDelay = 60_000),
    dltStrategy = DltStrategy.FAIL_ON_ERROR,
    include = { TransientException.class })
@KafkaListener(topics = "order-events", groupId = "email-service")
public void onOrder(OrderPlaced event) {
    emailService.send(event);
}

@DltHandler
public void onDead(OrderPlaced event, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String
    why) {
    alerts.notify("Dead letter: " + event.orderId() + " because " + why);
}
```

Spring creates the retry and dead letter topics for you.

#### Pros and cons

| Pros | Cons |
|---|---|
| **The main partition keeps flowing.** One bad message doesn't block others | **Ordering is broken** for that key (later events are processed first) |
| Handles **longer outages** (retry after 10 minutes) | **More topics**, more consumers, more to monitor |
| Spreads retries over a long time | **Duplicates** are likely, so idempotency is essential |
| Natural place to **escalate** to a dead letter topic | More complex to reason about, and to replay |

#### The ordering problem (from Concept 5)

```
Order 1001: E1 (OrderPlaced) fails → sent to retry-1.   E2 (OrderPaid) is processed
    immediately.
Later, E1 is retried. The result: E2 before E1.
```

**How to cope:**

- Make handlers **order-tolerant** (version numbers, a state machine, "ignore stale," Concept 5).
- For strict ordering, use **blocking retries** instead, or **park the key**: once a key has a failed message in retry, **send all later messages of that key to retry as well**, so their order is kept.

### Blocking vs non-blocking: choosing

| Question | Choose |
|---|---|
| Is **strict order per key** essential, and failures are brief? | **Blocking retries** (short) |
| Can failures last **minutes or hours**? | **Non-blocking retry topics**, or **pause consumption** |
| Is throughput important, and **one bad message must not stall others**? | **Non-blocking** |
| Are handlers **order-tolerant** and idempotent? | **Non-blocking** is easy |
| A **whole dependency is down**? | **Pause the consumer** (don't scatter messages) |
| A **permanent error** (bad format)? | **No retry.** Straight to the dead letter queue |

**A common production mix:**

1. **A few quick in-place retries** (1, 2, 4 seconds) for blips.
2. Then **retry topics** (1 minute, 10 minutes) for longer trouble.
3. Then the **dead letter topic** for humans.
4. If a **dependency is clearly down**, **pause** instead of burning through retries.

### What to retry (classify the exception)

```
try {
    handle(event);
} catch (TimeoutException | ServiceUnavailableException e) {
    throw e;                                     // transient: let the retry policy
        handle it
} catch (ValidationException | UnknownEventVersionException e) {
    deadLetter(event, e);                        // permanent: don't retry, park it
}
```

| Exception type | Action |
|---|---|
| Timeouts, 5xx, connection errors, lock timeouts | **Retry** |
| 4xx client errors (bad request), validation failures | **Don't retry**, dead letter |
| Deserialization errors, unknown schema | **Don't retry**, dead letter |
| Business rule failures ("insufficient funds") | Usually a **business outcome**, not an error. Publish a `PaymentFailed` event |
| Unexpected exceptions (bugs) | Retry a few times (in case it was transient), then dead letter, and **alert** |

**A "business failure" is not a technical failure.** An "insufficient funds" result is a **valid outcome**: record it, publish an event, and **move on**. Don't send it to retries.

### Limits that keep retries safe

| Limit | Why |
|---|---|
| **Max attempts** (for example 4 to 6) | Retrying forever hides bugs and wastes resources |
| **Max total time** | Bound the delay a message can accumulate |
| **Stay under** **`max.poll.interval.ms`** for in-place retries | Otherwise a rebalance kicks you out |
| **Idempotent handlers** | Every retry is a repeat delivery |
| **Per-attempt timeouts on external calls** | A hung call can't hold the thread forever |
| **A retry budget** (for example, at most 10% of requests may be retries) | Stops retry storms |

### Before/after: how an answer sounds

**Before**

> "If processing fails, we just retry until it works."

**After**

> "I'd split failures into transient and permanent. For transient ones, such as a database timeout or a 503, the consumer retries in place a few times with exponential backoff and jitter, kept short so it stays under the max poll interval. If the problem lasts longer, the message goes to a retry topic with a delay, so the partition keeps flowing, and handlers are version-checked so out-of-order processing is safe. If a whole dependency is down, we pause consumption instead. Permanent errors like malformed JSON are never retried. They go straight to a dead letter topic."

### Remember this

- **Classify failures:** transient (retry), dependency down (pause or delayed retry), disorder (retry later), permanent (don't retry).
- **Defaults are dangerous:** skipping on error, or "a few quick retries, then log and drop," loses messages silently.
- **Blocking retries** keep order but **block the partition**. Keep them **short**.
- **Retry topics** keep flowing but **break order**, so handlers must tolerate disorder.
- Use **exponential backoff with jitter**, **limit attempts**, **circuit breakers**, and **pause consumption** during real outages to avoid **retry storms**.
- Only retry **transient** errors. Treat **business failures** as normal outcomes (events), not exceptions.
- **Every retry is a duplicate**, so handlers must be **idempotent**.

### Quick self-check

Your consumer calls a payment provider that has been down for 20 minutes. Retrying in place would block the partition, and retry topics would scatter thousands of messages. What is the best approach?

*(Answer: **Pause the consumer** (stop fetching) while the provider is down, ideally triggered by a **circuit breaker**, and **resume** when it recovers. The messages stay **safely in Kafka**, order is kept, and nothing is retried in a storm or moved to a dead letter queue.)*

## Concept 6 (Part 2 of 2): Dead Letter Queues and Poison Messages

### The idea in one line

A **dead letter queue (DLQ)**, or **dead letter topic (DLT)** in Kafka, is a **parking place for messages that could not be processed**. It stops one bad message from blocking everything, while keeping the message safe so a person can **inspect it, fix the cause, and replay it**.

### The problem: the poison message

A **poison message** (or **poison pill**) is a message that **fails every time** it is processed.

```
Partition 3:  [ m100 | m101 | m102 (POISON) | m103 | m104 | ... ]

Consumer reads m102 → exception → retry → exception → retry → ...
m103, m104 and everything behind it never get processed
```

With plain retries, the consumer is **stuck forever** on that one message, and the **lag on that partition grows without limit**.

#### Common causes of poison messages

| Cause | Example |
|---|---|
| **Malformed data** | Broken JSON, a truncated Avro payload |
| **Schema mismatch** | A producer added a required field, or sent a version the consumer doesn't know |
| **Missing mandatory fields** | `orderId` is null |
| **A bug in the consumer** | A `NullPointerException` on an unusual value |
| **A business rule violation** | A refund for an order that never existed |
| **A reference that never resolves** | The customer ID points to a deleted customer |
| **A huge or odd message** | Triggers an out-of-memory error or a timeout |

#### The worst kind: failing before your code runs

A message that **can't even be deserialized** makes `poll()` itself throw, so your handler never sees it.

```
poll() → SerializationException at partition 3, offset 102
poll() → SerializationException at partition 3, offset 102     (the same one, again
    and again)
```

The consumer **loops forever** at the same offset. **Fix (Spring):** wrap the deserializer in an **`ErrorHandlingDeserializer`**, so the failure becomes a normal exception that the error handler can route to the DLT.

```
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.
    serializer.ErrorHandlingDeserializer
spring.kafka.consumer.properties.spring.deserializer.value.delegate.class=io.
    confluent.kafka.serializers.KafkaAvroDeserializer
```

### The idea: a dead letter queue

After a message has failed **too many times**, or fails with a **permanent error**, send it to the DLQ **along with details about why**, then **commit past it** so the consumer moves on.

```
order-events ──→ consumer ──fails permanently──→ order-events.DLT ──→ alert + human
    review
                    │
                    └─ commits the offset and continues with the next message
```

**What the DLQ gives you:**

| Benefit | Why it matters |
|---|---|
| **The main flow keeps moving** | One bad message can't block thousands of good ones |
| **Nothing is lost** | The message is kept, with its context |
| **A clear to-do list for humans** | "These 12 messages need attention" |
| **Replay after a fix** | Fix the bug or data, then send them back |
| **A signal** | A rising DLQ count is an early warning of a bug or a bad deploy |

### What to store with a dead letter

A bare message isn't enough. Store the **context** needed to understand and replay it.

| Store | Why |
|---|---|
| **The original payload and key** (unchanged, as bytes) | To replay it exactly |
| **Original topic, partition, and offset** | To find it, and to trace it |
| **The exception class, message, and stack trace** | To see **why** it failed |
| **The number of attempts** | To tell how persistent the failure was |
| **First failure and last failure timestamps** | To measure how long it has been broken |
| **Consumer group and service version** | To know **which code** failed |
| **A trace ID and event ID** | To follow it across services |

**In Spring Kafka, the dead letter publisher adds these as headers for you:**

`kafka_dlt-original-topic`, `kafka_dlt-original-partition`, `kafka_dlt-original-offset`, `kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message`, `kafka_dlt-exception-stacktrace`.

```
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    // after retries are exhausted, publish to "<topic>.DLT" and move on
    DeadLetterPublishingRecoverer recoverer = new
        DeadLetterPublishingRecoverer(template);

    DefaultErrorHandler handler = new DefaultErrorHandler(recoverer,
        new ExponentialBackOffWithMaxRetries(3));

    // permanent errors skip retries and go straight to the DLT
    handler.addNotRetryableExceptions(
        DeserializationException.class, ValidationException.class);
    return handler;
}
```

**A detail that trips people up:** by default, the recoverer sends the message to the **same partition number** in the DLT. So the DLT needs **at least as many partitions** as the source topic, or you must supply a **destination resolver**.

### How to design the DLQ

| Decision | Recommendation |
|---|---|
| **One DLQ per source topic**, or one shared? | **Per topic (or per consumer group)**: `order-events.email-service.DLT`. Easier to triage, replay, and own |
| **Retention** | **Long** (14 to 30 days, or more). Give humans time to react. Longer than the source topic's retention |
| **Format** | **Keep the original bytes** and put the error details in **headers**, so a replay is exact |
| **Access** | Restrict it. Dead letters often contain **personal data**, so apply the same privacy controls as the source |
| **Ownership** | The **team that owns the consumer** owns its DLQ and the alerts on it |
| **Partitions** | At least as many as the source topic (for same-partition routing) |
| **Compaction** | **Don't compact** a DLQ. You want every failed message, not just the latest per key |

### Alerting and monitoring: the DLQ is a smoke alarm

A DLQ that **nobody watches** is a **black hole**. Messages go in and are forgotten.

| Metric or alert | Meaning |
|---|---|
| **DLQ depth** (messages waiting) | Greater than 0 for too long means **someone must look** |
| **DLQ arrival rate** | A **sudden jump** often means a bad deploy or a schema change |
| **Age of the oldest dead letter** | How long a problem has been ignored |
| **DLQ rate as a share of traffic** | Above 1% is serious. Above 0.01% deserves a look |
| **Errors by exception type** | Tells you **which bug** (grouping by exception message) |

**Alert rules (examples):**

- Page someone if the DLQ rate jumps above a threshold for 5 minutes (probably a **bad deployment**).
- Open a ticket if any message has been in the DLQ for more than 24 hours.
- Show **DLQ depth** on the team dashboard, next to consumer lag.

### The triage process: what a human does

```
1. ALERT     DLQ depth is rising
2. INSPECT   read the dead letters: the payload, the exception, the original offset
3. DIAGNOSE  what kind of failure is it?
4. DECIDE    one of the four actions below
5. FIX       deploy a code fix, or repair the data
6. REPLAY    send fixed messages back for processing
7. VERIFY    confirm they were processed, and the DLQ is empty
8. PREVENT   add a validation, a schema check, or a test
```

| Diagnosis | Typical action |
|---|---|
| **A consumer bug** | Fix the code, deploy, then **replay** every dead letter |
| **A bad producer** (invalid data) | Fix the producer. **Repair or discard** the bad messages |
| **A temporary outage that outlasted the retries** | **Replay** as is |
| **Truly bad data that can never succeed** | **Discard** (record why), or fix the payload and replay |
| **A missing reference** (data arrived later) | **Replay** now that the data exists |

### Replaying (redriving) dead letters

#### Rule 1: fix the cause first

Replaying into the same bug just fills the DLQ again.

#### Rule 2: make it safe to repeat

A replay is another delivery, so handlers must be **idempotent** (Concept 4). Dead letters may even have been **partly processed** before they failed.

#### Rule 3: replay gently

Don't flood the consumer with 50,000 old messages at once. **Throttle**, replay in **batches**, and watch the error rate.

#### Ways to replay

| Method | How |
|---|---|
| **Replay tool or admin endpoint** | A small tool reads the DLT and **re-publishes to the original topic** (or a dedicated "replay" topic), with throttling and filters |
| **Re-publish to the original topic** | Simple, and the normal consumers handle it. Ordering for those keys may differ from the original |
| **A separate replay consumer group** | Reads the DLT, and calls the same handler, with its own rate limit |
| **Manual one-off** | For a handful of messages: fix the payload by hand, then publish |
| **SQS redrive** | Use the console or API ("start message move task") to move messages from the DLQ back to the source queue |

```
// a simple replay (careful: throttle, filter, and track what you replay)
for (ConsumerRecord<byte[], byte[]> dead : readDeadLetters()) {
    String originalTopic = header(dead, "kafka_dlt-original-topic");
    template.send(new ProducerRecord<>(originalTopic, dead.key(), dead.value()));
    rateLimiter.acquire();                    // don't flood the consumers
}
```

**Track what you replayed** (to avoid replaying twice), and add a header such as `replayed=true` and a **replay count**, so a message that **keeps failing** doesn't loop forever between the source and the DLQ.

#### Ordering after a replay

Replayed messages arrive **later** than newer messages for the same key. Handlers must **tolerate out-of-order** events (version numbers, "ignore if stale," Concept 5).

### Preventing poison messages in the first place

| Prevention | How it helps |
|---|---|
| **A Schema Registry with compatibility rules** | Producers **can't** publish an incompatible schema |
| **Validate before publishing** | Reject bad data **at the producer**, where it is cheapest to fix |
| **Contract tests** between producer and consumer | Catch breaking changes in the build |
| **Version your events** (`eventVersion` in the payload) | Consumers can handle or skip versions they don't know |
| **Be liberal in what you accept** | **Ignore unknown fields**, and use **defaults** for missing optional ones (Day 2: tolerant readers) |
| **Defensive consumer code** | Check nulls and ranges, and catch exceptions around each message |
| **Use** **`ErrorHandlingDeserializer`** | A bad byte sequence can't wedge the consumer |
| **Canary deployments** | A new consumer version that creates many dead letters is caught early |

### Other brokers: dead letters elsewhere

| Broker | How it works |
|---|---|
| **Amazon SQS** | A **redrive policy** sets a `maxReceiveCount` (for example 5). After that many failed receives, SQS moves the message to a **DLQ** automatically. Give the DLQ a **longer retention** than the source, because for standard queues the clock runs from the **original enqueue time**. A **redrive** feature moves messages back |
| **RabbitMQ** | A **dead letter exchange** (`x-dead-letter-exchange`). Messages go there when **rejected** (without requeue), when their **TTL expires**, or when the **queue length limit** is exceeded. Retry-with-delay can be built by combining a TTL and a DLX |
| **Azure Service Bus** | Each queue has a built-in **dead-letter sub-queue**, with reasons recorded |
| **Google Pub/Sub** | A **dead-letter topic** with a maximum delivery attempts setting |
| **Kafka** | **No built-in DLQ.** The client (for example Spring, Kafka Streams, or Connect's `errors.deadletterqueue.topic.name`) publishes to a DLT |

### Where the DLQ fits in the whole picture

```
                   ┌──────────────────────────────────────────────────┐
                   │       1. try again, a few times, briefly         │
order-events ──→ consumer ──┤   2. retry topics with delays (optional)  │
                   │       3. still failing, or permanent?            │
                   └────────────────────────┬─────────────────────────┘
                                            ▼
                                    order-events.DLT ──→ alert → triage → fix →
                                        replay
```

### What a DLQ does NOT solve

| Misuse | Why it is a problem |
|---|---|
| **Ignoring it** | A DLQ nobody reads just **hides failures** |
| **Using it for business outcomes** | "Insufficient funds" is not a failure. It is an **event** to publish |
| **Sending every error there instantly** | Transient errors need **retries** first |
| **Replaying without a fix** | The same messages come straight back |
| **Using it to hide a systemic outage** | A whole dependency being down is a **pause** case, not a **dead letter** case |
| **Losing the original message** | Always keep the **original bytes and headers** |
| **Unlimited replay loops** | Count replays, and cap them |

### Poison messages in ordered streams (a tricky case)

If order matters for a key, **skipping a message** (sending it to the DLQ) means that later messages for that key are processed **without it**.

```
Order 1001:  E1 (Placed) → dead letter.   E2 (Paid) is processed.   E3 (Shipped) is
    processed.
The order never "existed" for the consumer, so E2 and E3 may be wrong.
```

**Options:**

- Make handlers **tolerant** (park E2 and E3 until E1 is replayed), using a **state machine** and **version checks**.
- **Stop the key's stream**, and alert (strict, but it blocks that key).
- Accept it for **independent** events, where order isn't critical.

Decide this **deliberately** for each topic.

### A complete design: the order-events consumer

```
1. Deserializer      ErrorHandlingDeserializer, so bad bytes don't wedge the
    consumer
2. Handler           idempotent, version-checked, with timeouts on external calls
3. Transient errors  3 quick in-place retries (1, 2, 4 s, jittered), then a retry
    topic (5 min)
4. Dependency down   a circuit breaker pauses the consumer, and messages wait in
    Kafka
5. Permanent errors  straight to order-events.email-service.DLT (no retries)
6. DLT               30-day retention, same partitions, original bytes + error
    headers
7. Alerts            DLT depth above 0 for 1 h, an arrival-rate spike, and the
    oldest message age
8. Replay tool       throttled, filtered, with a replay counter, run only after a
    fix
9. Prevention        Schema Registry, contract tests, and canary deployments
```

### Before/after: how an answer sounds

**Before**

> "If a message fails, we send it to a dead letter queue."

**After**

> "Transient errors get a few short, jittered retries and then a delayed retry topic, and if a dependency is down we pause the consumer instead. Permanent errors, like malformed JSON or a failed validation, skip retries and go straight to a per-consumer dead letter topic, with the original bytes preserved and the exception, original topic, partition, and offset in headers. The consumer uses an error-handling deserializer, so a bad payload can't wedge it. The DLT has long retention and alerts on depth, arrival rate, and age, because an unwatched DLQ just hides failures. After a fix, a throttled replay tool re-publishes the messages, and handlers are idempotent and version-checked, so replays and out-of-order delivery are safe."

### Remember this

- A **poison message** fails **every time**, and with plain retries it **blocks the partition**.
- A **DLQ or DLT** parks it **with context**, so the consumer **moves on** and the message is **kept for humans**.
- Use an **`ErrorHandlingDeserializer`**, so unreadable bytes can't loop forever.
- **Store** the original bytes, topic, partition, offset, exception, attempts, and trace ID.
- **Alert on the DLQ** (depth, rate, age). An unwatched DLQ is a black hole.
- **Triage, fix the cause, then replay** gently, with **idempotent handlers**, and **cap replay loops**.
- **Prevent** poison with a **Schema Registry**, validation, contract tests, tolerant readers, and canaries.
- **Business outcomes aren't failures**, and a **dependency outage** calls for **pausing**, not dead lettering.

### Quick self-check

After a deploy, your DLT suddenly fills with thousands of messages that all fail with the same `NullPointerException`. What do you do, and in what order?

*(Answer: **Stop the damage first** (roll back the deploy, or pause the consumer), then **fix the bug**, deploy, and **replay the dead letters** with a throttled tool. Because replays are repeat deliveries, the handler must be **idempotent**. Afterwards, add a test and validation so it can't happen again.)*

### Concept 6 recap: Failure Handling (both parts)

| Part | Key point |
|---|---|
| 1. Failure types and retries | Classify failures. Short in-place retries with exponential backoff and jitter, retry topics for longer trouble (they break order), pause consumption for outages, and never retry permanent errors |
| 2. DLQs and poison messages | A DLQ parks a permanent failure with its context. Use an error-handling deserializer, alert on depth, rate, and age, then fix, replay with throttling and idempotent handlers, and prevent with schemas and validation |

## Concept 7: Backpressure and Consumer Lag

### The idea in one line

- **Consumer lag** is **how far behind** a consumer is: the number of messages written but not yet processed.
- **Backpressure** is **how a system pushes back** when a downstream part can't keep up, instead of letting work pile up until something breaks.

### Simple example: a sink

A tap fills the sink, and the drain empties it.

- Tap slower than the drain: the sink stays empty. Healthy.
- Tap faster than the drain: the water **rises**. That is **lag**.
- Water reaches the rim: it **overflows**. That is **data loss or an outage**.
- **Backpressure** is turning the tap down (or opening a bigger drain) **before** it overflows.

### What lag is

For each partition:

> **Lag = log end offset − committed offset**

```
Partition 0:  newest message written is offset 5,000   (log end offset)
              the group has committed offset 4,200      (its bookmark)
              lag = 800 messages
```

The **total lag** of a group is the sum over all its partitions.

#### Message lag and time lag

| Measure | Meaning | Why it matters |
|---|---|---|
| **Message lag** | How many messages are waiting | Easy to measure |
| **Time lag** | How **old** the oldest unprocessed message is | What users and the business feel |

```
Lag = 6,000 messages, and the consumer handles 1,000 per second  →  about 6 seconds
    behind
Lag = 6,000 messages, and the consumer handles 10 per second     →  about 10 minutes
    behind
```

The same message lag can be harmless or serious. **Time lag** is the better thing to alert on.

#### Lag is normal. The trend is what matters

| Pattern | What it means |
|---|---|
| **Small, steady lag** | Healthy. A consumer is never perfectly at zero |
| **A burst, then it drains** | A traffic spike that the consumers absorbed. Fine |
| **Growing without stopping** | **Trouble.** Arrivals exceed what the consumers can process |
| **Flat but large** | Stuck, or permanently slow. Investigate |
| **One partition high, others low** | A **hot partition**, or a **stuck consumer** on that partition |

### How to measure it

| Tool | What it gives |
|---|---|
| `kafka-consumer-groups.sh --describe --group email-service` | A one-off view of lag per partition |
| **Kafka JMX metrics** (`records-lag-max` on the consumer) | Lag from the client side |
| **Prometheus exporters** (kafka-exporter, Burrow) | Lag over time, with trend-based status |
| **Managed dashboards** (Confluent Control Center, AWS MSK and CloudWatch, Aiven) | Ready-made charts and alerts |
| **Application metric:** "age of the event when processed" (`now - event.timestamp`) | A true **end-to-end time lag**, which is the best SLO measure |

```
kafka-consumer-groups.sh --bootstrap-server broker:9092 --describe --group
    email-service

TOPIC         PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
order-events  0          4200            5000            800
order-events  1          5100            5110            10
order-events  2          3900            5050            1150
```

Here, partitions 0 and 2 are far behind, and partition 1 is fine, which points to a **per-partition** issue.

#### Set an SLO on freshness, and alert on it

Instead of a raw number, define: **"99% of order events are processed within 30 seconds."**

| Alert | Condition (example) |
|---|---|
| **Lag growing** | Total lag has **increased for 10 minutes** |
| **Time lag high** | The oldest unprocessed event is older than the SLO |
| **Lag approaching retention** | Time lag above **50% of topic retention** (a data-loss risk, below) |
| **A stuck partition** | The offset hasn't moved for 5 minutes while lag is above 0 |

### What causes lag

| Cause | How to recognise it |
|---|---|
| **A slow handler** (a slow database query, a slow API call) | Processing time per message is high, and lag grows on **all** partitions |
| **Too few consumers** | Fewer consumers than partitions, with each one at 100% CPU or busy |
| **Not enough partitions** | Consumers equal partitions, and still behind (the ceiling is reached) |
| **A hot partition** (skewed key) | One partition's lag is far above the others (Day 5 and Concept 5) |
| **A poison message** | One partition stuck at one offset, with repeated errors |
| **Rebalancing storms** | Frequent "rebalance" log lines, with lag spikes and processing gaps |
| **A crashing or restarting consumer** | The pod keeps restarting (crash loops, out-of-memory kills) |
| **Garbage collection pauses** or CPU throttling | Long pauses, with processing gaps |
| **A slow downstream dependency** | The consumer is waiting on another service, and **their** latency rose |
| **A burst of producer traffic** | Arrival rate jumped (a sale, a batch import, a replay) |
| **Poor fetch or poll tuning** | Tiny `max.poll.records` or fetch sizes cause many small, inefficient polls |
| **Retries stuck in place** | A blocking retry holds the partition (Concept 6) |
| **Network or broker trouble** | High fetch latency, under-replicated partitions |

### A diagnosis checklist

```
1. Is lag on ALL partitions, or ONE (or a few)?
      One   → hot key, poison message, or a stuck consumer on that partition
      All   → a capacity or downstream issue
2. Is lag GROWING, steady, or draining?
3. Are all consumers ALIVE?  (pods running, no restart loops, heartbeats fine)
4. Is the group REBALANCING a lot?
5. What is the processing time PER MESSAGE now, versus normally?
6. Did a DEPENDENCY slow down? (database, API, cache)
7. Did arrivals jump?  (producer rate, a replay, a batch job)
8. Did something CHANGE?  (a deploy, a config change, a schema change)
```

### How to reduce lag

#### 1. Make each message cheaper to process (usually the best first step)

| Technique | Example |
|---|---|
| **Batch database writes** | One `INSERT` of 200 rows instead of 200 separate inserts |
| **Remove N+1 calls** | Fetch related data in one query (Day 3) |
| **Cache lookups** | Cache a customer or product lookup instead of hitting the database each time |
| **Async I/O or parallel calls** | Call two independent services at the same time (Day 1: latency) |
| **Shorter timeouts on slow calls** | A hung call can't hold the consumer |
| **Move non-critical work elsewhere** | Publish a follow-up event for slow extras |
| **Faster serialisation** | Avro or Protobuf instead of large JSON |

```
// Batch processing: one database round trip for the whole poll
ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
List<Order> orders = records.records(...) → convert;
orderRepo.saveAll(orders);        // one batched insert
consumer.commitSync();
```

#### 2. Add consumers (up to the partition count)

```
Arrival rate:             5,000 messages per second
One consumer handles:       800 per second
Consumers needed:         5,000 ÷ 800 = 6.25 → 7, and about 9 or 10 with headroom
Partitions needed:        at least 10 (so each consumer has a partition)
```

**Remember the ceiling:** consumers beyond the partition count **sit idle** (Concept 3).

#### 3. Add partitions (a planned change)

Allows more consumers. It **changes** **`hash(key) % N`**, so keys may move, and **ordering for existing keys is disrupted** (Concept 5). Plan it as a migration, or **size partitions generously up front**.

#### 4. Process in parallel inside one consumer (carefully)

Hand messages to a **worker pool**, by **key**, so order per key is kept. You must:

- Keep order **per key** (one worker per key group).
- **Commit offsets only up to the lowest finished offset** per partition.
- Use a **bounded queue** (below), or memory will blow up.

#### 5. Fix hot partitions

A finer key, a **salted key**, a dedicated topic for the heavy key, or splitting work (Concept 5, Day 5).

#### 6. Stop rebalance storms

**Cooperative rebalancing**, **static membership**, a **smaller** **`max.poll.records`** (so a poll finishes inside `max.poll.interval.ms`), and fewer needless scale up or down events (Concept 3).

#### 7. Handle poison messages

Move them to the **DLQ** instead of letting them block a partition (Concept 6).

#### 8. Tune fetching

| Setting | Effect |
|---|---|
| `fetch.min.bytes` and `fetch.max.wait.ms` | **Bigger, fewer fetches** (better throughput, slightly more latency) |
| `max.poll.records` | Match to how much you can process within the poll interval |
| `max.partition.fetch.bytes` | Allow larger fetches per partition |

#### 9. Give consumers enough resources

CPU limits that throttle, too little memory (GC pauses), or a small thread pool can all produce lag. **Right-size** pods, and check for CPU throttling.

#### 10. Autoscale on lag

Scale consumers based on **lag**, not CPU. A tool such as **KEDA** (Kubernetes) has a Kafka scaler.

```
Target: about 1,000 messages of lag per consumer
Scale between 3 and 12 consumers (never above the partition count)
Add a cooldown, so it doesn't flap (each change triggers a rebalance)
```

**Cautions:** scaling **above the partition count does nothing**, and every scaling event causes a **rebalance**. Use cooperative rebalancing and sensible cooldowns.

### How long to catch up

```
Backlog:           2,000,000 messages
Arrival rate:      3,000 per second  (still arriving)
Consumer capacity: 5,000 per second

Net drain rate = 5,000 − 3,000 = 2,000 per second
Time to clear  = 2,000,000 ÷ 2,000 = 1,000 seconds ≈ 17 minutes
```

**If capacity ≤ arrival rate, the backlog never clears.** You must scale up, or reduce the arrivals.

### The danger: lag that outlives retention

Kafka deletes old messages by **retention** (for example, 7 days). If your consumer is so far behind that the **oldest unread message** is older than the retention, **Kafka deletes it before you read it**.

```
Retention: 7 days.   Consumer lag: 8 days of data.
→ The oldest day of messages is deleted before it is processed (silent DATA LOSS)
```

| Defence | Detail |
|---|---|
| **Alert early** | Time lag above 50% of retention |
| **Retention comfortably above your worst expected outage** | If a team might take 2 days to fix a bug, retention of 7 days is safer than 1 day |
| **Tiered storage** | Keeps old data cheaply in object storage, so long retention is affordable |
| **Reset deliberately** | If you must skip, choose it (`--to-latest`, or a time), and record what was skipped |

### Backpressure: what it means

> **Backpressure** is a signal flowing **backwards** (from the slow part toward the fast part) that says "slow down."

Without backpressure, the fast producer keeps pushing, and **something fills up**: memory, queues, disks, or a database, and then it **crashes**.

#### Kafka's built-in backpressure: the pull model

Consumers **pull** data at **their own pace** (`poll()`). The broker doesn't push messages onto them. A slow consumer simply **reads more slowly**, and the **log grows** (the buffer is the disk, which is large and cheap).

| System | Style | Backpressure |
|---|---|---|
| **Kafka** | **Pull** | **Natural.** The consumer controls its rate, and the log is the buffer |
| **RabbitMQ** | Push | Needs **prefetch limits** (`basic.qos`), so the broker doesn't flood a consumer |
| **SQS** | Pull (long polling) | Natural, and the consumer controls batch size |
| **Reactive streams** (Reactor, Akka Streams) | Demand-based | The consumer **requests N items** at a time |

So **Kafka itself doesn't slow producers**. It **absorbs the difference**. This is great for buffering (Concept 1), but it means **lag is the symptom**, and **you** must watch it.

#### Where backpressure still matters (and how to apply it)

**1. Inside the consumer, between** **`poll()`** **and your workers**

If you hand records to a **thread pool with an unbounded queue**, fast polling fills memory.

```
// Bounded queue + pause/resume = backpressure inside the consumer
BlockingQueue<ConsumerRecord<String,String>> queue = new ArrayBlockingQueue<>(1000);

while (running) {
    ConsumerRecords<String,String> records = consumer.poll(Duration.ofMillis(200));
    records.forEach(queue::offer);

    if (queue.remainingCapacity() < 100) {
        consumer.pause(consumer.assignment());       // stop fetching, but stay in
            the group
    } else if (queue.size() < 200) {
        consumer.resume(consumer.paused());          // the queue has drained, so
            resume
    }
}
```

Key points:

- `pause()` stops fetching **without leaving the group** (heartbeats continue, as long as you keep calling `poll()`).
- Always use **bounded queues**. An unbounded one hides the problem, then **runs out of memory**.

**2. At the producer: the buffer fills**

The Kafka producer holds unsent records in `buffer.memory` (32 MB by default).

| Situation | What happens |
|---|---|
| Brokers slow, or the producer sends faster than they accept | The buffer **fills** |
| Buffer full | `send()` **blocks** up to `max.block.ms` (60 s by default), then throws a `TimeoutException` |

That **blocking is backpressure** to your application. Handle it deliberately:

- **Don't** catch and ignore it.
- Slow the **upstream** work (an API returns `429` or `503`), or **queue to disk** (an outbox table, Concept 4), or **drop low-value events**.

**3. At the front door: rate limit the API**

If requests arrive faster than you can safely process, **limit them** at the gateway (Week 2: rate limiting).

```
HTTP 429 Too Many Requests
Retry-After: 5
```

**4. Producer quotas on the broker**

Kafka can limit a client's **bytes per second** (`producer_byte_rate`) and **request rate**, so one noisy producer can't starve the others.

**5. Load shedding: drop on purpose**

When overloaded, **drop the least important work** so important work succeeds.

| Strategy | Example |
|---|---|
| **Drop low-value events** | Click-stream samples, debug logs |
| **Sample** | Process 1 in 10 events during an overload |
| **Prioritise topics** | `payments` is served before `analytics` (separate topics and groups, with more consumers for the critical one) |
| **Keep only the latest** | For state updates, **skip stale** ones and process the newest (a compacted topic does this naturally) |
| **Fail fast with a clear error** | Better than timing out slowly |

**6. Priority lanes**

Don't put urgent and bulk work on the **same topic**. A large batch import can delay a customer's order.

```
order-events          (urgent, small, many consumers)
order-events-bulk     (large imports, fewer consumers, can lag)
```

#### The idea of a bounded system

**Every queue and buffer should have a limit**, and a defined behaviour **when the limit is reached** (block, shed, or reject). The dangerous setup is **unbounded** growth anywhere.

| Place | Bound it with |
|---|---|
| Kafka topic | Retention and disk size, with alerts on lag |
| Producer buffer | `buffer.memory`, `max.block.ms` |
| Consumer worker queue | A **bounded** queue, and pause/resume |
| Thread pools | Max pool size and a bounded queue, with a rejection policy |
| HTTP requests | Rate limits, timeouts, and concurrency limits (bulkheads) |
| Database connections | A pool limit, with a wait timeout |

### When is lag acceptable?

| Data | Acceptable lag |
|---|---|
| Analytics and reports | Minutes to hours |
| Search index updates | Seconds to a minute |
| Email and notifications | Seconds to minutes |
| Inventory changes shown to users | Seconds |
| Fraud checks, payment confirmations | **Sub-second to a few seconds** |

Match the **capacity, alerts, and priorities** to each consumer's freshness needs. Not everything needs real-time.

### Putting it together: a lag runbook

```
ALERT      Time lag for "email-service" is above 2 minutes and rising

CHECK      One partition or all?  Consumers alive?  Rebalancing?  Dependency slow?
    Arrivals up?

IMMEDIATE  scale consumers (up to the partition count) or pause non-critical
    producers;
           shed low-priority work if needed

FIX        batch writes, fix the slow dependency, fix the hot key, move the poison
    message to the DLQ

PREVENT    right-size partitions, autoscale on lag, set freshness SLOs, and alert at
    50% of retention
```

### Before/after: how an answer sounds

**Before**

> "If the consumers are slow, we'll just add more of them."

**After**

> "I'd watch time lag, not just message count, and alert when it grows for ten minutes or reaches half of retention, because beyond retention Kafka deletes unread messages. If lag is on one partition, it's a hot key or poison message. If it's on all of them, I'd check processing time and the downstream dependency. First I'd make each message cheaper, by batching writes and caching lookups. Then I'd scale consumers, but only up to the partition count, and autoscale on lag with a cooldown. Inside the consumer I'd use a bounded queue with pause and resume, so a fast poll can't exhaust memory. Under an overload, low-priority work like analytics is shed or lagged while payments stay on a separate, well-provisioned topic."

### Remember this

- **Lag = log end offset − committed offset.** Watch the **trend** and the **time lag** (age of the oldest unprocessed message), not just the count.
- Causes: **slow handlers, too few consumers or partitions, hot keys, poison messages, rebalances, crashes, slow dependencies, bursts**.
- Fixes: **cheaper processing (batching, caching), more consumers (up to the partitions), more partitions, fix hot keys, fewer rebalances, DLQ for poison, autoscale on lag**.
- **If capacity is below the arrival rate, the backlog never clears.**
- **Lag older than retention means data loss.** Alert at about 50% of retention.
- **Kafka is pull-based**, so it absorbs the gap, and **lag is the symptom**. **Bound every queue**, use **pause and resume**, **rate limits**, **quotas**, **load shedding**, and **priority lanes**.

### Quick self-check

Your consumer group handles 4,000 messages per second, but 5,000 per second are now arriving, and retention is 3 days. What happens over time, and what are two things you could do?

*(Answer: The backlog grows by **1,000 messages per second** and **never clears**, so time lag keeps rising, and if it passes the 3-day retention, Kafka **deletes unread messages**. You could **add consumers** (up to the partition count) or **speed up each message** (batching, caching), and, if that isn't enough, **shed low-priority work**. Also, set an alert at about half of retention.)*

## Day 8 Wrap-up

### Day 8 is complete

You've covered all 7 concepts:

1. Why use messaging (decoupling, buffering, async)
2. Queue vs log (RabbitMQ and SQS vs Kafka)
3. Kafka internals (topics, partitions, offsets, consumer groups, replication, speed, and the producer)
4. Delivery guarantees (at-most-once, at-least-once, effectively-once, idempotency, the outbox, and transactions)
5. Ordering (partitions and keys)
6. Failure handling (retries, dead letter queues, and poison messages)
7. Backpressure and consumer lag

### Practice for the rest of today (about 45 minutes)

- **Design an order-processing pipeline using Kafka.** Choose and justify:
    - The **topic(s)** and **partition count**
    - The **partition key**
    - The **consumer groups** (email, inventory, analytics, search) and how many consumers each
    - The **producer settings** (`acks`, idempotence, and the outbox)
    - The **commit strategy** and the **idempotency** technique for each consumer
    - The **retry and DLQ** plan
    - The **lag alerts** you would set
- **Explain what happens when a consumer crashes halfway through processing a message**, step by step, including what the next consumer sees, and why duplicates can happen.
- Write your one-page notes, one line per concept.

### You're done with Day 8 when

You can explain why at-least-once delivery forces you to make consumers idempotent.
