# Java Interview Answers

**Category 20: Kafka, Messaging & Event-Driven Architecture (55 Questions)**

# Questions

This set has **55 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is event-driven architecture, and what problems does it solve?

**Q2.** How do point-to-point and publish-subscribe messaging models differ?

**Q3.** What is Apache Kafka, and when would you use it?

**Q4.** How would you choose between Kafka, RabbitMQ, and ActiveMQ?

**Q5.** How does Kafka differ from Redis Pub/Sub in persistence, replay, and message delivery?

**Q6.** What are the main components of Kafka architecture, and how do they interact?

**Q7.** What is a Kafka topic, and how does it differ from a traditional message queue?

**Q8.** What is a partition, and why does Kafka divide topics into partitions?

**Q9.** What is an offset, and what does it identify?

**Q10.** What are brokers and clusters in Kafka?

**Q11.** What are producers and consumers, and how do messages flow between them?

**Q12.** What is a consumer group, and how does it support parallel processing?

**Q13.** What is a message key, and how does it influence partition selection?

**Q14.** What ordering guarantees does Kafka provide within and across partitions?

**Q15.** What is consumer lag, and how is it measured?

## Intermediate questions

**Q16.** How are partitions assigned when a consumer group has fewer, equal, or more consumers than partitions?

**Q17.** How can multiple consumer groups independently process the same topic?

**Q18.** How does a producer select a partition when a message has no key?

**Q19.** What are the differences between producer settings `acks=0`, `acks=1`, and `acks=all`?

**Q20.** How do producer batching, `batch.size`, and `linger.ms` affect throughput and latency?

**Q21.** What is an idempotent producer, and what kinds of duplicates does it prevent?

**Q22.** Why do Kafka consumers use a pull model?

**Q23.** How are consumer offsets stored, and what is the role of `__consumer_offsets`?

**Q24.** How do automatic and manual offset commits differ?

**Q25.** What are at-most-once, at-least-once, and exactly-once processing semantics?

**Q26.** What are replication factor, leader replicas, follower replicas, and in-sync replicas?

**Q27.** How does `min.insync.replicas` interact with producer acknowledgements?

**Q28.** What happens when a broker hosting a partition leader fails?

**Q29.** What is unclean leader election, and what availability and data-loss trade-offs does it introduce?

**Q30.** What triggers consumer rebalancing, and how does it affect in-progress processing?

**Q31.** How does cooperative rebalancing differ from eager rebalancing?

**Q32.** How do log retention and log compaction differ?

**Q33.** How do log segments, sequential disk access, and the operating system’s page cache contribute to Kafka performance?

**Q34.** What is KRaft, and how does its metadata management differ from ZooKeeper-based Kafka architecture?

**Q35.** How would you configure a producer and an `@KafkaListener` consumer in Spring Boot?

**Q36.** How would you configure JSON serialization and deserialization, including handling malformed messages?

**Q37.** How would you implement retries and dead-letter topics in Spring Kafka?

**Q38.** How do Kafka transactions support atomic writes and consume-transform-produce workflows?

## Advanced and scenario-based questions

**Q39.** A consumer processes a message successfully but crashes before committing its offset. What happens after restart, and how would you prevent duplicate business effects?

**Q40.** A consumer commits an offset before completing processing and then crashes. What processing guarantee has been compromised?

**Q41.** Consumers appear healthy, but lag keeps increasing. How would you identify the bottleneck and improve throughput?

**Q42.** Kafka reports zero consumer lag, but users still experience delayed processing. What would you investigate?

**Q43.** One partition receives significantly more traffic than others. How would you diagnose and address the imbalance?

**Q44.** How would you preserve processing order for all events belonging to the same customer or order while scaling consumers?

**Q45.** How can retries or moving failed records to another topic affect ordering, and how would you manage that trade-off?

**Q46.** How would you prevent duplicate processing or unsafe offset commits when partitions are reassigned during a rebalance?

**Q47.** A consumer group rebalances frequently during normal operation. What would you investigate, and how would you stabilize it?

**Q48.** A poison message repeatedly fails. How would you isolate it, retain diagnostic information, and safely reprocess it after a fix?

**Q49.** How would you evolve an event schema without breaking consumers that are deployed independently?

**Q50.** How would you replay historical events without unintentionally repeating external actions such as payments or notifications?

**Q51.** What are the boundaries of Kafka’s exactly-once semantics when processing also updates a database or calls an external API?

**Q52.** Under what configurations or failure conditions could acknowledged Kafka messages be lost?

**Q53.** A producer reports that an event was published, but the expected consumer never processes it. How would you investigate?

**Q54.** How would you select partition count, replication factor, and consumer concurrency for a high-throughput workload?

**Q55.** How would you design an Order → Payment → Inventory event flow, including event contracts, consumer groups, ordering, retries, and recovery?

---

# Part 1: Basic Questions

Versions used in this file: **Apache Kafka 4.x** (KRaft only: ZooKeeper was removed in 4.0), **Spring Boot 3.5 / 4.0** with **Spring for Apache Kafka 3.3 / 4.0**, Java 21/25. Since Kafka 3.0 producers default to `acks=all` and `enable.idempotence=true`; Kafka 4.0 changed the `linger.ms` default from 0 to 5 ms (KIP-1030) and made the **new consumer group protocol** (KIP-848, `group.protocol=consumer`) generally available. Running example: an order platform publishing `OrderPlaced`, `PaymentCompleted` and `StockReserved` events.

## Q1. What is event-driven architecture, and what problems does it solve?

### Meaning

In an **event-driven architecture (EDA)**, components communicate by **producing and reacting to events**: facts about something that happened ("OrderPlaced", "PaymentFailed"). The producer publishes the event without knowing who consumes it; consumers subscribe and react independently.

```text
Order service --OrderPlaced--> [ event broker (Kafka) ] --> Payment service
                                                        --> Inventory service
                                                        --> Notification service
                                                        --> Analytics
```

### Problems it solves

| Problem | How EDA helps |
|---|---|
| **Tight coupling** between services | The producer doesn't call or even know consumers; new consumers can be added without changing it |
| **Temporal coupling** | Consumers can be down; the broker keeps events until they come back |
| **Cascading failures** from synchronous chains | No waiting on downstream services in the request path |
| **Scalability under spikes** | The broker absorbs bursts; consumers process at their own pace |
| **Data distribution** | Other services build local copies/read models from events (no shared DB) |
| **Audit and replay** | With a log like Kafka, history can be re-read to rebuild state or feed new systems |
| **Real-time reactions** | Fraud detection, notifications, dashboards react within milliseconds of the fact |

### Costs to mention

Eventual consistency; harder debugging (flows are implicit, need tracing); duplicates and ordering to handle; event schema governance; more infrastructure.

### Event types

- **Event notification**: "Order 42 placed" (consumers fetch details if needed).
- **Event-carried state transfer**: the event includes the data consumers need (no callback).
- **Event sourcing**: events are the source of truth (File 19, Q30).

## Q2. How do point-to-point and publish-subscribe messaging models differ?

| | **Point-to-point (queue)** | **Publish-subscribe (topic)** |
|---|---|---|
| Delivery | Each message is consumed by **exactly one** consumer | Each message is delivered to **every subscriber** |
| Consumers | Compete for messages (competing consumers) | Each subscriber gets its own copy/stream |
| Typical meaning | **Command / work item**: "process this payment" | **Event**: "order placed", interesting to many |
| After consumption | Message removed from the queue (traditional brokers) | Stays available for other subscribers (Kafka keeps it for retention period) |
| Examples | RabbitMQ queue, JMS queue, SQS | JMS topic, RabbitMQ fanout exchange, SNS, Kafka topic |

```text
Point-to-point:   producer -> [queue] -> consumer A   (msg 1)
                                      -> consumer B   (msg 2)    each message to one

Pub-sub:          producer -> [topic] -> subscriber X (all msgs)
                                      -> subscriber Y (all msgs)
```

### Kafka combines both

**Consumer groups** give pub-sub **between** groups (every group gets every message) and point-to-point **within** a group (each partition, and therefore each message, goes to one member) (Q12, Q17).

## Q3. What is Apache Kafka, and when would you use it?

### Meaning

**Apache Kafka** is a **distributed, partitioned, replicated commit log**: an event streaming platform that stores streams of records durably, in order per partition, and lets many consumers read them independently at their own pace.

Key characteristics:

- **Persistent log**: messages are kept for a retention period (or forever with compaction), not deleted when read.
- **High throughput**: millions of messages/s per cluster through sequential I/O, batching, compression, zero-copy.
- **Horizontal scalability**: topics split into partitions spread across brokers.
- **Durability and availability**: replication across brokers.
- **Replay**: consumers can rewind to any offset or timestamp.
- **Ecosystem**: Kafka Connect (integration with databases, S3, Elasticsearch), Kafka Streams (stream processing), Schema Registry.

### When to use it

| Use case | Example |
|---|---|
| **Event-driven microservices** | OrderPlaced consumed by payment, inventory, notifications |
| **Event streaming / real-time analytics** | Clickstreams, fraud detection, metrics pipelines |
| **Log and metrics aggregation** | Ship logs from thousands of hosts |
| **Change data capture** | Debezium streams DB changes into Kafka for search indexing, caches, data lakes |
| **Data integration backbone** | Decouple many sources and sinks via Kafka Connect |
| **Event sourcing / audit logs** | Durable, ordered history |
| **Stream processing** | Kafka Streams/Flink computing aggregates, joins, windows |

### When not to use it

Simple task queues with per-message acknowledgement, priorities, delayed delivery or complex routing (RabbitMQ/SQS fit better); request-response RPC; very low volume where operating Kafka isn't worth it (consider a managed service or a simpler broker). Kafka 4.x **share groups** (KIP-932, queue-like semantics: early access in 4.0, preview in 4.1) are narrowing the gap for queue use cases.

## Q4. How would you choose between Kafka, RabbitMQ, and ActiveMQ?

| Aspect | **Kafka** | **RabbitMQ** | **ActiveMQ (Classic / Artemis)** |
|---|---|---|---|
| Model | Distributed log; consumers track offsets | Smart broker: exchanges route to queues; broker tracks acks | JMS broker: queues and topics |
| Retention | Time/size-based retention, replay any time | Messages removed once acknowledged (Streams add log-like retention) | Removed once consumed |
| Throughput | Very high (millions/s) | High (tens of thousands/s per queue; more with streams/clusters) | Moderate to high (Artemis is faster than Classic) |
| Ordering | Per partition | Per queue (single consumer) | Per queue (message groups) |
| Routing | Topic + partition key; filtering by consumers | **Rich routing**: direct, topic (wildcards), fanout, headers exchanges | Selectors, virtual topics |
| Per-message features | Limited: no priorities, no per-message TTL/delay natively | Priorities, TTL, delayed messages (plugin), DLX, per-message ack/nack | JMS features: priorities, scheduled delivery, transactions, XA |
| Consumer scaling | Bounded by partition count per group | Any number of competing consumers | Any number |
| Protocols | Kafka binary protocol | AMQP 0-9-1, AMQP 1.0, MQTT, STOMP | JMS/OpenWire, AMQP, STOMP, MQTT |
| Ecosystem | Connect, Streams, Schema Registry, huge ecosystem | Plugins, management UI | Java EE/Jakarta EE integration |
| Ops | Partitions, replication, KRaft; more to tune | Simpler for small/medium setups | Simple for JMS-centric estates |

### Decision guide

- **Kafka**: event streaming, high throughput, multiple independent consumers, replay, data pipelines, event sourcing/CDC.
- **RabbitMQ**: task/work queues, complex routing, per-message acknowledgement and retry, priorities, request-reply, lower volumes with flexible patterns.
- **ActiveMQ/Artemis**: existing JMS/Jakarta EE applications, XA transactions with JMS, legacy integration.

Many organisations run Kafka for events and RabbitMQ (or SQS) for work queues.

## Q5. How does Kafka differ from Redis Pub/Sub in persistence, replay, and message delivery?

| Aspect | **Kafka** | **Redis Pub/Sub** | (Redis Streams, for comparison) |
|---|---|---|---|
| **Persistence** | Written to disk, replicated; kept for the retention period | **None**: messages exist only in flight | Stored in memory (optionally persisted with AOF/RDB) |
| **Replay** | Yes: seek to any offset/timestamp | **No** | Yes, by ID range |
| **Offline subscribers** | Get all messages when they reconnect | **Miss** everything sent while disconnected | Consumer groups track pending entries |
| **Delivery guarantee** | At-least-once (or exactly-once with transactions) | **At-most-once, fire-and-forget** | At-least-once with XACK |
| **Slow consumers** | Fall behind (lag), data still on disk | Disconnected when output buffer limit exceeded (messages dropped) | Backlog grows in memory |
| **Load sharing** | Consumer groups over partitions | No: every subscriber gets every message | Consumer groups |
| **Ordering** | Per partition | Per channel per connection | Per stream |
| **Scale** | Horizontally via partitions, disk-based (TBs) | Memory-bound; cluster shards channels (sharded pub/sub in Redis 7) | Memory-bound |
| **Latency** | Low milliseconds | Sub-millisecond | Sub-millisecond |

### When Redis Pub/Sub is right

Ephemeral, real-time notifications where losing a message is acceptable: cache invalidation broadcasts, live dashboards, chat typing indicators, WebSocket fan-out across app instances.

### When Kafka is right

Business events that must not be lost, need multiple independent consumers, and may need replay.

## Q6. What are the main components of Kafka architecture, and how do they interact?

```text
                  +-------------- Kafka cluster ----------------+
Producers  ---->  | Broker 1       Broker 2       Broker 3      |  ----> Consumer groups
(write to topic   | orders-P0 (L)  orders-P0 (F)  orders-P1 (L) |        (read partitions,
 partitions,      | orders-P1 (F)  orders-P2 (L)  orders-P2 (F) |         commit offsets)
 choose by key)   |                                             |
                  | KRaft controller quorum (metadata: topics,  |
                  | partitions, leaders, ISR, configs, ACLs)    |
                  +---------------------------------------------+
L = leader replica, F = follower replica
```

| Component | Role |
|---|---|
| **Broker** | Server that stores partition data on disk and serves produce/fetch requests |
| **Cluster** | Group of brokers working together |
| **Topic** | Named stream of records (e.g. `orders.placed`) |
| **Partition** | Ordered, append-only log; unit of parallelism and replication |
| **Replica (leader/follower)** | Copies of a partition on different brokers; the leader handles reads/writes, followers replicate |
| **Controller (KRaft)** | Manages metadata, leader elections and broker membership via a Raft quorum |
| **Producer** | Client that writes records to topics (chooses partition, batches, retries) |
| **Consumer / consumer group** | Clients that read records; a group shares the partitions of a topic |
| **Group coordinator** | Broker that manages a consumer group's membership, assignment and committed offsets (`__consumer_offsets`) |
| **Record** | Key, value, headers, timestamp; stored at an offset |
| Ecosystem | Schema Registry (schemas), Kafka Connect (integration), Kafka Streams (processing) |

### Interaction flow

1. The producer fetches metadata (which broker leads which partition), picks a partition (by key hash or sticky partitioning), batches records and sends them to the **leader**.
2. The leader appends to its log; **followers** fetch and replicate; once in-sync replicas have it (with `acks=all`), the leader acknowledges.
3. Consumers in a group are assigned partitions by the group coordinator, **pull** records from leaders (or nearest replica with rack-aware fetching), process them and **commit offsets**.
4. The controller quorum handles broker failures by electing new leaders from in-sync replicas.

## Q7. What is a Kafka topic, and how does it differ from a traditional message queue?

### Meaning

A **topic** is a named, durable, **append-only log** of records, split into partitions. Producers append; consumers read by position (offset).

| | **Kafka topic** | **Traditional queue** (RabbitMQ classic queue, JMS queue, SQS) |
|---|---|---|
| Consumption | **Non-destructive**: reading doesn't delete | **Destructive**: message removed after acknowledgement |
| Retention | Time/size or compaction, independent of consumption | Until consumed (or TTL) |
| Multiple consumers | Any number of consumer groups, each with its own position | One consumer per message (unless fanned out to several queues) |
| Position tracking | **Consumer** owns its offset | **Broker** tracks per-message state (delivered, acked) |
| Replay | Rewind to any offset/timestamp | Not possible once acknowledged |
| Ordering | Per partition | Per queue (with one consumer) |
| Parallelism | Max = partitions per group | Unlimited competing consumers |
| Per-message ack/retry | No: commit is a position (all earlier records considered done) | Yes: ack/nack/requeue individual messages |
| Priorities, delays | Not native | Often supported |

### Practical consequence

In Kafka, a failed message can't just be "nacked" while later ones proceed: the consumer commits positions, so failure handling uses retries in place, retry topics or DLTs (Q37, Q45).

## Q8. What is a partition, and why does Kafka divide topics into partitions?

### Meaning

A **partition** is an **ordered, immutable, append-only sequence of records** stored on a broker. A topic is made up of one or more partitions; each record in a partition gets a sequential **offset**.

```text
Topic orders.placed (3 partitions)
P0: [0][1][2][3][4][5] ->      (append at the end)
P1: [0][1][2][3] ->
P2: [0][1][2][3][4] ->
```

### Why partitions

| Reason | Explanation |
|---|---|
| **Parallelism** | Each partition can be consumed by a different consumer in a group: 12 partitions → up to 12 consumers working in parallel |
| **Scalability** | Partitions spread across brokers, so a topic's storage and throughput exceed one machine |
| **Ordering where it matters** | Order is guaranteed **within** a partition; records with the same key go to the same partition, so per-key order is kept |
| **Replication unit** | Each partition is replicated independently (leader + followers) |
| **Load distribution** | Leaders of different partitions live on different brokers |

### Trade-offs of partition count

- More partitions → more parallelism, but also more open files, more replication traffic, longer recovery/leader elections, more memory in clients (a batch buffer per partition), and longer rebalances.
- You can **increase** partitions later but not decrease them, and increasing changes the key → partition mapping (breaks per-key ordering for existing keys during transition) (Q54).

## Q9. What is an offset, and what does it identify?

### Meaning

An **offset** is a **sequential, 64-bit position** of a record **within one partition**. The first record is offset 0, the next 1, and so on. Offsets are never reused.

```text
Partition orders.placed-2:
offset:  0    1    2    3    4    5    6
        [r0] [r1] [r2] [r3] [r4] [r5] [r6]
                         ^ committed offset = 4 for group "payment"
                                (next record to read is 4)
log-end offset = 7 (next offset to be written)
```

### What it identifies

- A record is uniquely identified by **(topic, partition, offset)**. Offset 5 in partition 0 and offset 5 in partition 1 are unrelated records.

### Related offsets

| Offset | Meaning |
|---|---|
| **Committed offset** (per group, per partition) | Where the group will resume: the **next** record to process (last processed + 1) |
| **Current position** | What the consumer will fetch next in this session |
| **Log-end offset (LEO)** | Offset of the next record to be appended |
| **High watermark** | Highest offset replicated to all in-sync replicas; consumers can read only up to it |
| **Last stable offset** | For `read_committed` consumers: up to the first open transaction |
| **Log start offset** | Earliest offset still retained (older ones deleted by retention) |

Offsets may have **gaps** (compacted topics, transaction markers), so don't assume `offset + 1` always exists.

Consumers can **seek** to an offset, the beginning, the end, or a **timestamp** (`offsetsForTimes`) for replay.

## Q10. What are brokers and clusters in Kafka?

### Broker

A **broker** is a Kafka server process. It:

- stores partition replicas on disk as log segments,
- handles produce requests (as leader) and fetch requests (from consumers and follower replicas),
- replicates data from leaders for partitions where it's a follower,
- may act as **group coordinator** and **transaction coordinator** for some groups/transactions.

### Cluster

A **cluster** is a set of brokers (typically 3 or more) that together host all topics. Partitions and their replicas are spread over brokers for load balancing and fault tolerance.

```text
Cluster (KRaft mode)
 Controllers (quorum of 3): metadata log, leader elections
 Broker 101: P0-leader, P1-follower, P2-follower
 Broker 102: P1-leader, P2-follower, P0-follower
 Broker 103: P2-leader, P0-follower, P1-follower
 A client connects to any broker (bootstrap servers) and learns the full metadata.
```

### Points to know

- **Bootstrap servers**: clients need only a few broker addresses to discover the whole cluster.
- **Controllers** (KRaft) can run as dedicated nodes (recommended for production) or combined with brokers (small/dev clusters).
- **Rack awareness** (`broker.rack`) spreads replicas across availability zones; consumers can fetch from the closest replica (`client.rack`).
- Scaling: add brokers, then **reassign partitions** to them (they don't move automatically; use `kafka-reassign-partitions` or tools like Cruise Control).

## Q11. What are producers and consumers, and how do messages flow between them?

### Producer

A client that **publishes records** to topics. Responsibilities: serialize key/value, choose the partition, batch and compress records, send them to the partition leader, handle acknowledgements and retries.

### Consumer

A client that **reads records** from partitions, usually as part of a **consumer group**. Responsibilities: join the group, get assigned partitions, poll records, deserialize, process, and commit offsets.

### Flow of one message

```text
1. Producer: send(topic="orders.placed", key="order-42", value=OrderPlaced{...})
2. Serializer converts key/value to bytes; partitioner: hash("order-42") % 12 = 5
3. Record added to the batch for partition 5 (RecordAccumulator); sent when batch is
   full or linger.ms passes
4. Leader of partition 5 appends it to its log at offset 1,203
5. Followers replicate; with acks=all, leader acks once all in-sync replicas have it
6. Producer callback / future completes with (partition 5, offset 1203)
7. Consumer in group "payment" assigned partition 5 polls -> receives the record
8. Consumer processes it, then commits offset 1204 for partition 5
```

### Decoupling

The producer doesn't know consumers exist; consumers can be added, removed, or be offline. Each group reads at its own pace.

## Q12. What is a consumer group, and how does it support parallel processing?

### Meaning

A **consumer group** is a set of consumers sharing a `group.id` that **cooperatively consume** a topic: each partition is assigned to **exactly one consumer in the group** at a time.

```text
Topic with 6 partitions; group "payment-service" with 3 consumers:
consumer A: P0, P1
consumer B: P2, P3
consumer C: P4, P5
-> 3x parallelism; each record processed by one member of the group
```

### How it enables parallel processing

- **Scaling out**: add consumers (up to the number of partitions) and partitions get redistributed (**rebalance**).
- **Fault tolerance**: if consumer B dies, its partitions move to A and C, which continue from the last committed offsets.
- **Independent groups**: another group (e.g. `analytics`) reads the same topic separately with its own offsets.
- **Ordering preserved per partition**: one consumer per partition means records in a partition are processed in order (unless the consumer itself parallelises internally).

### Coordination

The **group coordinator** (a broker) tracks members via heartbeats and assigns partitions. With the classic protocol, a consumer leader computes the assignment (assignors such as `CooperativeStickyAssignor`); with the **new protocol (KIP-848, Kafka 4.0 GA)**, the broker computes assignments and rebalances are incremental and faster.

## Q13. What is a message key, and how does it influence partition selection?

### Meaning

Every Kafka record has an optional **key** (bytes) alongside its value. The key is used for **partitioning**, **ordering**, and **compaction**.

### Partition selection (default partitioner)

| Key | Partition chosen |
|---|---|
| **Key present** | `murmur2(keyBytes) % numPartitions` (positive): same key → same partition, always (as long as the partition count doesn't change) |
| **No key** | Sticky partitioning: the producer fills a batch for one partition, then switches (Q18) |
| **Explicit partition** in the `ProducerRecord` | That partition, ignoring the key |
| Custom `Partitioner` | Your logic |

### Why keys matter

```text
key = orderId
OrderPlaced(order-42)    -> P5
PaymentCompleted(order-42) -> P5   (same partition -> processed in order)
OrderShipped(order-42)   -> P5
```

- **Ordering**: all events for an entity (order, customer, account) go to one partition and are consumed in order.
- **Log compaction**: the latest record per key is kept (Q32).
- **Locality**: a consumer handling a key's partition can cache that entity's state (Kafka Streams state stores).

### Choosing a key

Pick the entity whose events must be ordered (`orderId`, `customerId`, `accountId`). Watch for **skew**: a key with huge traffic (one giant tenant) creates a hot partition (Q43).

## Q14. What ordering guarantees does Kafka provide within and across partitions?

| Scope | Guarantee |
|---|---|
| **Within a partition** | Records are stored and delivered to consumers **in the order they were appended** (offset order) |
| **Across partitions** | **No ordering guarantee**: records in P0 and P1 can be consumed in any relative order |
| **Per key** | Ordered, because one key maps to one partition (with a stable partition count and default partitioner) |
| **Per producer** | Records from one producer to one partition are appended in send order, provided retries can't reorder them: guaranteed with the **idempotent producer** (default since 3.0) even with up to 5 in-flight requests |

### Things that can break per-key ordering

- Increasing the **partition count** (keys remap to different partitions).
- Producer retries **without idempotence** and `max.in.flight.requests.per.connection > 1`.
- **Multiple producers** writing the same key concurrently (their relative order is whatever order the leader receives them).
- Consumer-side **parallel processing** within a partition (thread pools, async processing) or **retry topics** that move a failed record out of line (Q45).
- Custom partitioners or explicit partition choices that vary for the same key.

### If you need a global order

Use a single partition (limits throughput to one consumer), or order by a sequence number/timestamp at the consumer for bounded windows. Usually per-entity ordering is what the business actually needs.

## Q15. What is consumer lag, and how is it measured?

### Meaning

**Consumer lag** is how far a consumer group is behind the end of a partition:

```text
lag (per partition) = log-end offset (or high watermark) - committed offset of the group

P3: log-end offset 10,500; group "payment" committed 10,200  -> lag = 300 records
```

Total lag for a group is the sum over partitions; **max lag per partition** is often more telling (one stuck partition).

### How to measure

| Tool | Notes |
|---|---|
| `kafka-consumer-groups.sh --bootstrap-server ... --describe --group payment` | Shows CURRENT-OFFSET, LOG-END-OFFSET, LAG per partition and the consumer owning it |
| Consumer client metrics | `records-lag`, `records-lag-max` (per partition, from the consumer's fetch position) via Micrometer (`kafka.consumer.fetch.manager.records.lag.max`) |
| External exporters | Burrow, kafka-lag-exporter, Kafka exporter for Prometheus, Confluent/MSK/Aiven built-in metrics |
| **Time lag** | Better for alerting: now − timestamp of the last consumed record, or estimated seconds to catch up (lag / consumption rate) |

### Interpreting

- Growing lag → consumers too slow or stuck (Q41).
- Stable but non-zero lag → normal at high throughput.
- Lag on one partition only → hot partition, poison message, or a stuck consumer (Q43, Q48).
- **Zero lag doesn't mean fast processing** if work is handed off asynchronously after commit (Q42).

# Part 2: Intermediate Questions

## Q16. How are partitions assigned when a consumer group has fewer, equal, or more consumers than partitions?

Rule: **each partition is assigned to at most one consumer in a group; one consumer can own several partitions.**

```text
Topic with 6 partitions

Fewer consumers (2):   C1: P0 P1 P2     C2: P3 P4 P5        each handles 3 partitions
Equal (6):             C1:P0 C2:P1 C3:P2 C4:P3 C5:P4 C6:P5  one each: max parallelism
More consumers (8):    C1..C6 one partition each; C7, C8 IDLE (standby only)
```

| Case | Effect |
|---|---|
| **Fewer** | Every partition is consumed, but some consumers carry more load; scaling out helps |
| **Equal** | Maximum parallelism for this group |
| **More** | Extra consumers sit idle; useful only as hot standbys for faster failover. Adding consumers beyond the partition count doesn't increase throughput |

### Assignment strategies

| Strategy | Behaviour |
|---|---|
| `RangeAssignor` | Per topic, contiguous ranges; can be uneven across multiple topics (the first consumers get more) |
| `RoundRobinAssignor` | Round robin over all partitions |
| `StickyAssignor` | Balanced and keeps previous assignments where possible (eager) |
| `CooperativeStickyAssignor` | Sticky + **incremental cooperative** rebalancing (Q31) |
| **New protocol (KIP-848)** | Assignment computed by the **broker** (`uniform` or `range` server-side assignors), incremental by design |

The default `partition.assignment.strategy` for the classic protocol is `[RangeAssignor, CooperativeStickyAssignor]`.

### Note

Parallelism **within** one consumer is possible (Spring Kafka `concurrency`, which creates several consumers in one app; or Confluent Parallel Consumer for per-key parallelism within a partition), but the partition count still bounds the number of Kafka consumers per group.

## Q17. How can multiple consumer groups independently process the same topic?

Each consumer group:

- has its **own committed offsets** per partition (stored in `__consumer_offsets` keyed by group + topic + partition),
- receives **every record** of the topic,
- progresses at its own speed, and can be reset/replayed independently.

```text
Topic orders.placed
 group "payment-service"      committed P0=10,500   (real time)
 group "analytics"            committed P0=7,200    (batch-ish, behind)
 group "search-indexer-v2"    committed P0=0        (new: replaying from the start)
```

### Why this matters

- New consumers can be added without touching producers or other consumers.
- A slow or broken consumer group (analytics down for hours) doesn't affect others; data stays on disk for the retention period.
- Replays (`kafka-consumer-groups --reset-offsets --to-datetime ...`) affect only that group.

### Requirements

- **Unique `group.id` per logical consumer application** (all instances of payment-service share one group id; different services use different ones).
- Retention long enough for the slowest group to keep up (or the group loses data that's been deleted, and resets per `auto.offset.reset`).
- Each group needs its own error handling (DLTs per group, e.g. `orders.placed.payment-service.DLT`).

## Q18. How does a producer select a partition when a message has no key?

### Sticky partitioning (current behaviour)

Since Kafka 2.4 (KIP-480) and refined in 3.3 (KIP-794, "strictly uniform sticky partitioner"), keyless records are **not** spread round-robin record by record. Instead:

1. The producer picks a partition and keeps sending keyless records to it ("sticks"), filling a batch.
2. When the batch is sent (full via `batch.size`, or `linger.ms` expired), it switches to another partition.
3. KIP-794 makes the switch based on bytes produced and favours partitions whose brokers are faster (less queued data), avoiding skew toward slow brokers.

```text
Old round robin:   r1->P0 r2->P1 r3->P2 r4->P0 ...   many tiny batches
Sticky:            r1..r200 -> P0 (one batch), r201..r400 -> P1, ...  larger batches
```

### Why

Larger batches → fewer requests, better compression, lower latency at the same throughput, while partitions still get an even share over time.

### Consequences

- Keyless records have **no ordering relationship**; use a key whenever related records must stay ordered.
- `RoundRobinPartitioner` still exists if you explicitly want per-record round robin (it has known unevenness issues with batching).
- The deprecated `DefaultPartitioner`/`UniformStickyPartitioner` classes are replaced by built-in logic when `partitioner.class` is unset.

## Q19. What are the differences between producer settings `acks=0`, `acks=1`, and `acks=all`?

| Setting | Producer considers the write successful when... | Durability | Latency | Possible loss |
|---|---|---|---|---|
| `acks=0` | Sent over the socket; **no response** awaited | Lowest | Lowest | Lost on any broker/network problem; producer retries meaningless; no offsets returned |
| `acks=1` | The **leader** has written it to its log (page cache) | Medium | Low | Lost if the leader crashes before followers replicate and a follower becomes leader |
| `acks=all` (`-1`) | **All in-sync replicas** have it | Highest (with `min.insync.replicas >= 2`) | Higher (waits for replication) | Only if all ISR fail together, or with unclean election / `min.insync.replicas=1` (Q52) |

**Default since Kafka 3.0: `acks=all`** (and `enable.idempotence=true`, which requires `acks=all`).

### Example of acks=1 loss

```text
Leader B1 appends record at offset 100, acks the producer
B1 crashes before follower B2 fetched offset 100
B2 becomes leader without offset 100 -> acknowledged record lost
```

### Choosing

- Business events (orders, payments): `acks=all` + `min.insync.replicas=2` with RF=3.
- High-volume telemetry where small loss is acceptable: `acks=1` (or 0) for lower latency.

## Q20. How do producer batching, `batch.size`, and `linger.ms` affect throughput and latency?

### How batching works

The producer groups records per partition into **batches** in memory (`RecordAccumulator`). A sender thread ships a batch when:

- the batch reaches **`batch.size`** bytes (default **16,384** = 16 KB), or
- **`linger.ms`** has passed since the batch was created (default **5 ms since Kafka 4.0**, previously 0), or
- the producer is flushed/closed, or memory (`buffer.memory`, default 32 MB) is under pressure.

### Effects

| Setting | Higher value | Lower value |
|---|---|---|
| `batch.size` | Bigger batches: higher throughput, better compression, more memory per partition | More requests, less efficient |
| `linger.ms` | Waits to fill batches: higher throughput, slightly higher latency at low load | Lower latency, smaller batches |
| `compression.type` (`lz4`, `zstd`, `snappy`) | Compresses whole batches; bigger batches compress better; less network/disk | — |

```text
linger.ms=0, low traffic:   each record sent almost alone -> many tiny requests
linger.ms=10, batch 64 KB:  records accumulate up to 10 ms -> fewer, larger requests
```

### Tuning guidance

- Throughput-oriented pipelines: `linger.ms=10–50`, `batch.size=64–256 KB`, `compression.type=lz4` or `zstd`.
- Latency-sensitive: keep `linger.ms` small (default 5 is a good balance); at high load batches fill anyway, so latency stays low.
- Watch metrics: `batch-size-avg`, `records-per-request-avg`, `record-queue-time-avg`, `request-latency-avg`, `buffer-available-bytes`.
- `max.in.flight.requests.per.connection` (default 5) allows pipelining; with idempotence, ordering is still preserved.

## Q21. What is an idempotent producer, and what kinds of duplicates does it prevent?

### Meaning

With `enable.idempotence=true` (**default since Kafka 3.0**), each producer gets a **producer ID (PID)**, and each record batch carries a **sequence number per partition**. The broker remembers the last sequence numbers per PID and partition and **discards duplicates** or rejects out-of-order batches.

```text
Producer sends batch seq=7 to P3 -> broker writes it -> ack lost (network)
Producer retries batch seq=7      -> broker sees seq 7 already written
                                     -> acks without writing it again
```

### What it prevents

| Prevented | Not prevented |
|---|---|
| Duplicates caused by the **producer's internal retries** (lost acks, timeouts, leader changes) within one producer session | Duplicates from the **application** calling `send()` twice (e.g. after an exception it retries itself) |
| Reordering due to retries with multiple in-flight requests (up to 5) | Duplicates after a **producer restart** (new PID), e.g. an outbox relay crash and resend |
| | Duplicates across **different producers** sending the same event |
| | Consumer-side duplicates (reprocessing after a crash before commit) |

### Requirements

`acks=all`, `retries > 0` (default `Integer.MAX_VALUE`, bounded by `delivery.timeout.ms`, default 2 min), `max.in.flight.requests.per.connection <= 5`. The client enables these automatically unless you configure conflicting values (then it errors or disables idempotence, depending on whether you explicitly set it).

### Beyond

For exactly-once across restarts and across topics/partitions: **transactions** with a stable `transactional.id` (Q38). For end-to-end business deduplication: event IDs and idempotent consumers.

## Q22. Why do Kafka consumers use a pull model?

In Kafka, consumers **fetch** (pull) records from brokers at their own pace, rather than brokers pushing.

### Advantages

| Advantage | Explanation |
|---|---|
| **Consumer controls the rate** | A slow consumer simply falls behind (lag) instead of being overwhelmed; natural backpressure |
| **Efficient batching** | Consumers fetch large batches (`fetch.min.bytes`, `fetch.max.wait.ms`, `max.partition.fetch.bytes`), good for throughput |
| **Simple broker** | Broker doesn't track per-consumer delivery state or push buffers; it just serves reads by offset |
| **Replay and rewind** | Consumer chooses the offset to read from, at any time |
| **Heterogeneous consumers** | Real-time services and hourly batch jobs read the same topic in their own way |
| **Long polling** | `fetch.max.wait.ms` (default 500 ms) avoids busy polling when no data is available: the broker holds the request until data arrives or the timeout expires |

### Downsides and how they're handled

- Possible empty polls when idle → solved by long polling.
- The consumer must poll regularly: exceeding **`max.poll.interval.ms`** (default 5 min) between polls makes the consumer leave the group (rebalance) (Q47).

Push-based systems (RabbitMQ) use prefetch limits to approximate the same backpressure.

## Q23. How are consumer offsets stored, and what is the role of `__consumer_offsets`?

### Storage

Committed offsets are stored in Kafka itself, in the internal **compacted topic `__consumer_offsets`** (default 50 partitions, replication factor 3).

```text
key:   (group.id, topic, partition)          e.g. ("payment-service", "orders.placed", 5)
value: (committed offset, leader epoch, metadata, commit timestamp)
Compaction keeps only the latest commit per key.
```

### How it works

- Each group is mapped to one partition of `__consumer_offsets` via `hash(group.id) % 50`; the **leader broker of that partition is the group coordinator**.
- Consumers send `OffsetCommit` requests to the coordinator, which appends them to `__consumer_offsets`.
- On startup or after a rebalance, consumers send `OffsetFetch` to learn where to resume.
- The coordinator also stores group membership/metadata records there.

### Retention and missing offsets

- Committed offsets for a group expire after **`offsets.retention.minutes`** (default 7 days) once the group is empty (no active members).
- If no committed offset exists (new group or expired), the consumer uses **`auto.offset.reset`**: `latest` (default: skip history), `earliest` (read from the start), or `none` (throw an error).

### History

Before Kafka 0.9, offsets lived in ZooKeeper, which scaled poorly for frequent commits.

### External storage (optional)

Offsets can also be stored in your own database **atomically with processing results** (then `seek()` to them on assignment): a way to get exactly-once effects with a database sink (Q51).

## Q24. How do automatic and manual offset commits differ?

| | **Automatic** (`enable.auto.commit=true`) | **Manual** |
|---|---|---|
| When commits happen | Every `auto.commit.interval.ms` (default 5 s), during `poll()`, committing the offsets **returned by the previous poll** | When your code calls `commitSync()`/`commitAsync()` or, in Spring Kafka, according to `AckMode` |
| Control | None over timing relative to processing | Commit only after successful processing |
| Risk | With synchronous processing in the poll loop, roughly at-least-once; with **async processing** (hand-off to another thread) records can be committed before they're processed → **loss** on crash | Code must handle commits correctly; too-frequent sync commits reduce throughput |
| Typical use | Simple, loss-tolerant consumers | Business-critical processing |

### Spring Kafka

Spring Kafka **sets `enable.auto.commit=false`** by default and commits on your behalf according to the listener container's **`AckMode`**:

| AckMode | Commit behaviour |
|---|---|
| `BATCH` (default) | After all records returned by a poll have been processed by the listener |
| `RECORD` | After each record is processed |
| `TIME` / `COUNT` / `COUNT_TIME` | After a time/count threshold |
| `MANUAL` | Listener calls `ack.acknowledge()`; commit queued and done at the next poll cycle |
| `MANUAL_IMMEDIATE` | `ack.acknowledge()` commits immediately on the consumer thread |

```java
@KafkaListener(topics = "orders.placed", groupId = "payment-service")
public void on(OrderPlaced event, Acknowledgment ack) {   // ack-mode: manual
    paymentService.handle(event);
    ack.acknowledge();
}
```

### Commit semantics

Committing offset N for a partition means "everything before N is done": you can't commit record 7 while record 5 failed (except by skipping 5).

## Q25. What are at-most-once, at-least-once, and exactly-once processing semantics?

| Semantics | Meaning | How it arises | Risk |
|---|---|---|---|
| **At-most-once** | Each record processed **0 or 1** times | Commit offsets **before** processing; or producer `acks=0`/no retries | **Loss**: crash after commit, before processing |
| **At-least-once** | Each record processed **1 or more** times | Process **then** commit; producer retries | **Duplicates**: crash after processing, before commit |
| **Exactly-once** | Effects happen **once** | Kafka transactions for Kafka-to-Kafka; or idempotent/transactional sinks | Complexity; only within Kafka's boundaries natively (Q51) |

```text
At-most-once:  poll -> commit -> process (crash here = record lost)
At-least-once: poll -> process -> commit (crash here = record reprocessed)
```

### Exactly-once in practice

- **Kafka → Kafka** (consume-transform-produce): transactions with `sendOffsetsToTransaction` and `isolation.level=read_committed` (Kafka Streams: `processing.guarantee=exactly_once_v2`) (Q38).
- **Kafka → database**: at-least-once delivery **plus** idempotent processing (dedupe table, upserts, store offsets in the same DB transaction): "effectively once".
- **Kafka → external API**: at-least-once plus an idempotency key on the API call; true exactly-once isn't possible without the external system's cooperation.

### Typical choice

**At-least-once with idempotent consumers** is the industry default for business events.

## Q26. What are replication factor, leader replicas, follower replicas, and in-sync replicas?

| Term | Meaning |
|---|---|
| **Replication factor (RF)** | Number of copies of each partition across brokers. RF=3 → one leader + two followers; survives the loss of 2 brokers without data loss (availability depends on `min.insync.replicas`) |
| **Leader replica** | The replica that handles all **produce** requests and, by default, **fetch** requests for the partition |
| **Follower replica** | Continuously fetches from the leader to stay a copy; can serve reads with rack-aware fetching (KIP-392, `replica.selector.class`); becomes leader if the leader fails |
| **In-sync replicas (ISR)** | The leader plus followers that are **caught up**: they have fetched up to the leader's log end within **`replica.lag.time.max.ms`** (default 30 s) |

```text
orders.placed-P0, RF=3
 Broker 1: leader     offsets 0..1000
 Broker 2: follower   offsets 0..1000   in ISR
 Broker 3: follower   offsets 0..940    fell behind > 30 s -> removed from ISR
ISR = {1, 2}
```

### Why ISR matters

- With `acks=all`, the leader waits only for the **ISR**, not all replicas, so a slow broker doesn't block writes.
- **High watermark** = the highest offset replicated to all ISR members; consumers only see records up to it, so they never read data that could disappear after a failover.
- On leader failure, a new leader is elected **from the ISR** (clean election) so no acknowledged data is lost.
- If the ISR shrinks below `min.insync.replicas`, `acks=all` writes are rejected (Q27).

### Recommended

RF=3 across three racks/availability zones (`broker.rack`), `min.insync.replicas=2`, `acks=all`. Kafka 4.x also adds **eligible leader replicas** (KIP-966), which make leader election safer when the ISR shrinks.

## Q27. How does `min.insync.replicas` interact with producer acknowledgements?

### Meaning

`min.insync.replicas` (broker/topic setting, **default 1**) is the minimum number of in-sync replicas (including the leader) that must acknowledge a write when the producer uses **`acks=all`**.

| RF | `min.insync.replicas` | `acks=all` behaviour |
|---|---|---|
| 3 | 1 (default) | Write succeeds even if only the leader has it: a single broker failure can lose acknowledged data |
| 3 | **2 (recommended)** | Write succeeds once leader + at least 1 follower have it; tolerates 1 broker down for writes, and acknowledged data survives 1 failure |
| 3 | 3 | Every replica must be in sync: any single broker down blocks writes |

### When the ISR is too small

If ISR size < `min.insync.replicas`, a produce with `acks=all` fails with **`NotEnoughReplicasException`** (or `NotEnoughReplicasAfterAppendException` if the ISR shrank after the append). The producer retries until `delivery.timeout.ms`, then reports the failure. The partition remains **readable**.

### Interaction with `acks`

- `min.insync.replicas` has **no effect** for `acks=0` or `acks=1`: those still succeed with just the leader.
- So durability needs **both**: producer `acks=all` **and** topic `min.insync.replicas>=2`.

### Trade-off

Higher values → stronger durability, lower write availability. RF=3 with min ISR=2 is the standard balance: one broker can be down (maintenance, failure) without blocking writes or risking acknowledged data.

## Q28. What happens when a broker hosting a partition leader fails?

### Sequence

```text
1. Broker 1 (leader of P0) crashes
2. The KRaft controller notices missed broker heartbeats
   (broker.session.timeout.ms, 9 s by default)
3. Controller elects a new leader for P0 from the ISR (e.g. Broker 2)
   and bumps the leader epoch
4. Metadata update propagates to all brokers
5. Producers get NOT_LEADER_OR_FOLLOWER errors, refresh metadata, and retry to Broker 2
   (idempotent producer: no duplicates from these retries)
6. Consumers' fetches fail, they refresh metadata and continue fetching from Broker 2
   from their current position
7. ISR shrinks to {2, 3}; Broker 1 is out of the ISR
8. When Broker 1 restarts, it truncates any un-replicated tail to the leader-epoch boundary,
   catches up as a follower and rejoins the ISR
9. Preferred leader election (auto.leader.rebalance.enable) later moves leadership back
```

### Impact

- **Brief unavailability** of that partition for writes (seconds), visible as increased producer latency/retries.
- **No loss of acknowledged data** with `acks=all`, RF=3, `min.insync.replicas=2` and clean election.
- Records acknowledged with **`acks=1`** but not yet replicated are **lost**.
- If the ISR had only the failed leader and unclean election is disabled, the partition is **offline** until that broker returns (Q29).
- **Controlled shutdown** (normal restarts) moves leadership away **before** stopping, so planned restarts cause almost no disruption.

## Q29. What is unclean leader election, and what availability and data-loss trade-offs does it introduce?

### Meaning

**Unclean leader election** allows a replica that is **not in the ISR** (an out-of-date follower) to become leader when no in-sync replica is available.

Setting: `unclean.leader.election.enable` (broker/topic), **default `false`**.

```text
ISR shrinks to {Broker 1} only (followers 2 and 3 lagging)
Broker 1 (leader, offsets up to 1000) dies
Broker 3 is alive but only has offsets up to 900

unclean=false: partition OFFLINE until Broker 1 comes back  -> consistency, no loss
unclean=true:  Broker 3 becomes leader at 900  -> available, offsets 901-1000 LOST
               and when Broker 1 returns it truncates to match -> loss is permanent
```

| | Clean only (default) | Unclean allowed |
|---|---|---|
| Availability | Partition unavailable until an ISR member returns | Partition available immediately |
| Data | No acknowledged data lost | **Acknowledged records can be lost**; consumers may also see offsets reused for different records |
| Use for | Orders, payments, anything business-critical | Metrics, logs, telemetry where availability beats completeness |

### Better approaches than enabling it

- RF=3 across racks/zones and `min.insync.replicas=2` make "ISR of one" rare.
- Monitor `UnderReplicatedPartitions`, `UnderMinIsrPartitionCount`, `OfflinePartitionsCount`.
- As a last resort during an incident, enable unclean election **for one topic temporarily** (dynamic config), knowingly accepting loss.

## Q30. What triggers consumer rebalancing, and how does it affect in-progress processing?

### Triggers

| Trigger | Example |
|---|---|
| A consumer **joins** the group | Scaling up, deployment starting new pods |
| A consumer **leaves** gracefully | Shutdown, scaling down (sends LeaveGroup) |
| A consumer is **considered dead** | No heartbeats for `session.timeout.ms` (default 45 s): crash, network issue, long GC |
| A consumer **exceeds `max.poll.interval.ms`** | Processing a poll's records took longer than 5 minutes (default): the consumer proactively leaves |
| **Subscription changes** | Topic pattern subscription matches a new topic; consumer changes its topics |
| **Partition count changes** | Partitions added to a subscribed topic |
| Group coordinator change | Broker hosting the coordinator fails over |

### Effect on in-progress processing (classic eager protocol)

```text
1. Rebalance starts: ALL consumers revoke ALL partitions (onPartitionsRevoked)
2. Processing stops group-wide ("stop the world") until the new assignment arrives
3. Records being processed when revoked: if their offsets weren't committed,
   the new owner reprocesses them -> duplicates
4. A consumer that left due to max.poll.interval.ms may still finish processing
   and try to commit -> CommitFailedException (no longer owns the partition)
```

### Mitigations

- **Commit before revocation**: in `ConsumerRebalanceListener.onPartitionsRevoked`, commit processed offsets (Spring Kafka does this for you when possible) (Q46).
- **Cooperative rebalancing** or the **new KIP-848 protocol**: only moved partitions are revoked (Q31).
- **Static membership** (`group.instance.id`): a restarting pod rejoins with the same ID within the session timeout without triggering a rebalance.
- Keep processing per poll short: lower `max.poll.records`, or raise `max.poll.interval.ms` for known slow processing.
- **Idempotent processing** so reprocessing after a rebalance is harmless.

## Q31. How does cooperative rebalancing differ from eager rebalancing?

| | **Eager** (Range, RoundRobin, Sticky assignors) | **Cooperative incremental** (`CooperativeStickyAssignor`) | **New protocol** (KIP-848, `group.protocol=consumer`) |
|---|---|---|---|
| Revocation | **Every** consumer revokes **all** partitions at the start | Only partitions that **move** are revoked | Only moving partitions; coordinated by the broker |
| Processing during rebalance | Whole group stops | Unaffected partitions keep being processed | Same, with less coordination overhead |
| Rounds | One | Two (revoke moved partitions, then assign them) | Continuous reconciliation; no group-wide barrier |
| Who computes assignment | Group leader (a client) | Group leader (a client) | **Group coordinator (broker)** |
| Impact of one consumer joining | Short global pause | Only partitions moved to the new consumer pause | Minimal |

```text
Eager, consumer C3 joins (6 partitions, C1: P0-P2, C2: P3-P5):
  all revoke -> [nothing processed] -> C1: P0,P1  C2: P3,P4  C3: P2,P5
Cooperative:
  round 1: C1 revokes P2, C2 revokes P5 only (others keep processing)
  round 2: C3 gets P2, P5
```

### Enabling

- Classic protocol: `partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor` (the default list already includes it; migrate from Range with a two-step rolling restart).
- Kafka 4.0+: `group.protocol=consumer` on clients (brokers support it by default); server-side assignors (`group.consumer.assignors`), client `group.remote.assignor`.

### Code implications

With cooperative protocols, `onPartitionsRevoked` is called only for partitions actually taken away, and `onPartitionsAssigned` only for new ones; listeners must not assume "revoke all, then assign all".

## Q32. How do log retention and log compaction differ?

| | **Retention (delete policy)** | **Compaction** |
|---|---|---|
| Setting | `cleanup.policy=delete` (default) | `cleanup.policy=compact` (or `compact,delete`) |
| What's removed | Whole **old segments** after time/size limit | Older records **for the same key**; the **latest value per key** is kept |
| Controls | `retention.ms` (default 7 days), `retention.bytes` (default unlimited), `segment.ms`/`segment.bytes` | `min.cleanable.dirty.ratio`, `min.compaction.lag.ms`, `delete.retention.ms` (how long tombstones stay) |
| Deleting a key | Not possible individually | Write a **tombstone** (key with `null` value) |
| Result | A time window of all events | A **snapshot**: current state of every key |
| Typical use | Event streams: orders placed, clicks, logs | Changelogs: customer profile by ID, configuration, Kafka Streams state store changelogs, `__consumer_offsets`, CDC "latest row" topics |

```text
Compaction example (key: customerId)
before:  C1:{email a}  C2:{x}  C1:{email b}  C3:{y}  C1:{email c}  C2:null
after:   C3:{y}  C1:{email c}  (C2 removed after tombstone retention)
```

### Notes

- Compaction never touches the **active segment**; recent duplicates remain until segments roll and the cleaner runs.
- Offsets are preserved (gaps appear); ordering of the remaining records is unchanged.
- `compact,delete` keeps the latest per key **and** removes everything older than the retention time.
- Compaction is **not** a substitute for deduplication within the retention window: consumers can still see several values per key.

## Q33. How do log segments, sequential disk access, and the operating system's page cache contribute to Kafka performance?

### Log segments

Each partition is a directory of **segment files** (`00000000000000001000.log` plus `.index` and `.timeindex`); the active segment receives appends; segments roll at `segment.bytes` (default 1 GB) or `segment.ms` (default 7 days).

- **Cheap retention**: deleting old data = deleting whole files (no per-record deletes).
- **Fast lookups**: sparse offset and time indexes find the file position for an offset/timestamp quickly.
- Compaction works segment by segment.

### Sequential disk access

- Writes are **appends** to the end of the active segment; consumers usually read **sequentially** too.
- Sequential I/O is orders of magnitude faster than random I/O on HDDs and still significantly faster on SSDs; the OS can prefetch (read-ahead) and coalesce writes.

### OS page cache

- Kafka writes to the **page cache** and lets the OS flush to disk asynchronously (durability comes from **replication**, not fsync per message; `flush.messages`/`flush.ms` are normally left unset).
- Consumers that keep up read **recent data straight from memory**, without disk reads.
- Kafka keeps a small JVM heap (e.g. 6 GB) and leaves the rest of RAM to the page cache, avoiding GC pressure from caching data in the heap.

### Other contributors

| Technique | Effect |
|---|---|
| **Zero-copy** (`sendfile`) | Data goes from page cache to the socket without copying into user space (not with TLS, which needs encryption in user space) |
| **Batching** end to end | Producers send batches; brokers store them as-is; consumers fetch batches: fewer syscalls and requests |
| **Compression** of whole batches | Less network and disk; brokers don't recompress if codecs match |
| **Partitioning** | Parallel I/O across disks and brokers |

### Consequence for operations

Lagging consumers that read old data cause disk reads that can evict hot data from the page cache, slowing everyone; size RAM for the "hot" window and watch for large catch-up reads. **Tiered storage** (KIP-405, GA in 3.9) moves old segments to object storage.

## Q34. What is KRaft, and how does its metadata management differ from ZooKeeper-based Kafka architecture?

### Meaning

**KRaft** (Kafka Raft) is Kafka's built-in **consensus-based metadata management**: a quorum of **controller** nodes stores cluster metadata in an internal, replicated **metadata log** (`__cluster_metadata`) using the Raft protocol. **Kafka 4.0 removed ZooKeeper support completely**: every 4.x cluster runs in KRaft mode.

| | **ZooKeeper mode (legacy, ≤ 3.x)** | **KRaft mode** |
|---|---|---|
| Metadata store | External ZooKeeper ensemble | Internal metadata log replicated by Raft among controllers |
| Controller | One broker elected as controller; loads full state from ZooKeeper on failover | Quorum of controllers; one active, others hot standbys with the log already in memory |
| Metadata propagation | Controller pushes updates to brokers via RPCs | Brokers **replicate the metadata log** (pull), applying events in order |
| Controller failover | Slow for large clusters (reload all metadata) | Near-instant |
| Partition scale | Practical limits around ~200k partitions per cluster | Designed for millions of partitions |
| Operations | Two distributed systems to run, secure, upgrade and monitor | One system, one security model and config style |
| Deployment | Brokers + ZK nodes | Combined mode (broker+controller, dev/small) or dedicated controllers (production: 3 or 5) |

### Migration

Clusters on ZooKeeper must migrate to KRaft on **Kafka 3.x** (using the 3.9 bridge release's migration tooling) before upgrading to 4.x.

### Impact on developers

Mostly transparent: clients connect to brokers exactly as before (clients never needed ZooKeeper after the old consumer was removed). Admin tooling uses `--bootstrap-server` (or `--bootstrap-controller` for controller operations) instead of `--zookeeper`.

## Q35. How would you configure a producer and an `@KafkaListener` consumer in Spring Boot?

### Dependency

`org.springframework.kafka:spring-kafka` (version managed by Spring Boot). Boot auto-configures `KafkaTemplate`, `ProducerFactory`, `ConsumerFactory` and the listener container factory from `spring.kafka.*` properties.

### Configuration

```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all                          # default since Kafka 3.0, explicit for clarity
      compression-type: lz4
      properties:
        enable.idempotence: true
        linger.ms: 10
        delivery.timeout.ms: 120000
    consumer:
      group-id: payment-service
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: >-
        org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: >-
          org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: "com.shop.events"
        max.poll.records: 200
        partition.assignment.strategy: >-
          org.apache.kafka.clients.consumer.CooperativeStickyAssignor
    listener:
      ack-mode: record                   # commit after each successfully processed record
      concurrency: 3                     # 3 consumers in this instance
      observation-enabled: true          # tracing through Micrometer
```

(With Spring Kafka 4.0 / Boot 4, Jackson 3 based `JacksonJsonSerializer`/`JacksonJsonDeserializer` are the preferred classes; the Jackson 2 `JsonSerializer`/`JsonDeserializer` are deprecated.)

### Topic declaration (optional, auto-created at startup by `KafkaAdmin`)

```java
@Bean
NewTopic ordersPlaced() {
    return TopicBuilder.name("orders.placed").partitions(12).replicas(3)
            .config(TopicConfig.MIN_IN_SYNC_REPLICAS_CONFIG, "2").build();
}
```

### Producer

```java
@Service
class OrderEventsPublisher {
    private final KafkaTemplate<String, OrderPlaced> kafka;

    OrderEventsPublisher(KafkaTemplate<String, OrderPlaced> kafka) { this.kafka = kafka; }

    public CompletableFuture<SendResult<String, OrderPlaced>> publish(OrderPlaced e) {
        return kafka.send("orders.placed", e.orderId(), e)        // key = orderId
                .whenComplete((res, ex) -> {
                    if (ex != null) log.error("Publish failed for {}", e.orderId(), ex);
                    else log.debug("Published to {}-{}@{}", res.getRecordMetadata().topic(),
                            res.getRecordMetadata().partition(),
                            res.getRecordMetadata().offset());
                });
    }
}
```

### Consumer

```java
@Component
class OrderPlacedListener {

    @KafkaListener(topics = "orders.placed", groupId = "payment-service")
    public void onOrderPlaced(@Payload OrderPlaced event,
                              @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                              @Header(KafkaHeaders.OFFSET) long offset) {
        paymentService.startPayment(event);       // idempotent by event.orderId()
    }
}
```

### Important details

- `concurrency` > number of partitions leaves consumers idle.
- An exception thrown from the listener goes to the container's error handler (`DefaultErrorHandler`: by default 9 retries with no backoff delay, then log and skip): configure it explicitly (Q37).
- Use `@RetryableTopic` or a `DeadLetterPublishingRecoverer` for poison messages.
- Testing: `@EmbeddedKafka` or Testcontainers Kafka.

## Q36. How would you configure JSON serialization and deserialization, including handling malformed messages?

### The problem

If a consumer's deserializer throws (invalid JSON, unknown type, schema mismatch), the exception happens **inside `poll()`**, before your listener. Without special handling the consumer can't skip the record: it fails on the same offset forever (**poison pill**).

### Solution: `ErrorHandlingDeserializer` + DLT

```yaml
spring:
  kafka:
    consumer:
      value-deserializer: >-
        org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      key-deserializer: >-
        org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: >-
          org.springframework.kafka.support.serializer.JsonDeserializer
        spring.deserializer.key.delegate.class: >-
          org.apache.kafka.common.serialization.StringDeserializer
        spring.json.trusted.packages: "com.shop.events"
        spring.json.value.default.type: "com.shop.events.OrderPlaced"
        spring.json.use.type.headers: false        # don't trust producer's class names
```

`ErrorHandlingDeserializer` catches the exception and passes a `null` value plus the failure (in a header) to the container; the **error handler** recognises a `DeserializationException` as **not retryable** and hands the record to the recoverer immediately.

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,
            (rec, ex) -> new TopicPartition(rec.topic() + ".DLT", rec.partition()));
    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2));
}
```

The DLT record keeps the **original raw bytes**, plus headers with the exception class, message, stack trace, and original topic/partition/offset, for diagnosis and later reprocessing.

The DLT producer must be able to write the raw bytes: use a `KafkaTemplate` with `ByteArraySerializer` for the value (or Spring's `DelegatingByTypeSerializer`) so failed records are republished unchanged.

### Serialization choices and safety

| Topic | Practice |
|---|---|
| Type information | Prefer a **fixed target type per topic** (`spring.json.value.default.type`) or a mapping of short type IDs (`spring.json.type.mapping=orderPlaced:com.shop.events.OrderPlaced`) instead of producer class names in headers |
| Trusted packages | Never use `*` with type headers from untrusted producers |
| Unknown fields | Configure Jackson `FAIL_ON_UNKNOWN_PROPERTIES=false` so additive schema changes don't break consumers |
| Dates/money | ISO-8601 timestamps, decimals as strings or `BigDecimal` |
| Schemas | For many teams, use **Avro/Protobuf/JSON Schema with a Schema Registry** to validate compatibility at publish time (Q49) |

## Q37. How would you implement retries and dead-letter topics in Spring Kafka?

### Option 1: Blocking retries + DLT (`DefaultErrorHandler`)

Retries happen **in place**: the container re-seeks the failed record, so later records in the same partition wait. Simple and order-preserving.

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,      // explicit DLT naming
            (rec, ex) -> new TopicPartition(rec.topic() + ".DLT", rec.partition()));
    var backOff = new ExponentialBackOffWithMaxRetries(4);         // 4 retries
    backOff.setInitialInterval(500);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(5_000);
    var handler = new DefaultErrorHandler(recoverer, backOff);
    handler.addNotRetryableExceptions(ValidationException.class,
            DeserializationException.class);                       // straight to the DLT
    return handler;
}
```

Boot wires a single `CommonErrorHandler` bean into the auto-configured container factory.

Be aware: long blocking backoffs must stay within `max.poll.interval.ms`; Spring Kafka pauses/resumes the consumer to keep the session alive during backoff.

### Option 2: Non-blocking retries with retry topics (`@RetryableTopic`)

Failed records are published to **retry topics** with delays; the main partition keeps flowing.

```java
@RetryableTopic(
        attempts = "4",                                   // 1 original + 3 retries
        backoff = @Backoff(delay = 1_000, multiplier = 5.0, maxDelay = 60_000),
        exclude = { ValidationException.class },          // not retryable -> DLT directly
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE)
@KafkaListener(topics = "orders.placed", groupId = "payment-service")
public void on(OrderPlaced event) {
    paymentService.startPayment(event);
}

@DltHandler
public void onDlt(OrderPlaced event,
                  @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
    alerting.deadLetter("orders.placed", event.orderId(), error);
}
```

```text
orders.placed --fail--> orders.placed-retry-0 (1 s) --fail--> orders.placed-retry-1 (5 s)
             --fail--> orders.placed-retry-2 (25 s) --fail--> orders.placed-dlt
```

### Comparison

| | Blocking (`DefaultErrorHandler`) | Non-blocking (`@RetryableTopic`) |
|---|---|---|
| Ordering per partition | **Preserved** | **Not preserved** for failed records (later records overtake them) |
| Throughput during failures | Partition stalls during retries | Main topic keeps flowing |
| Long delays | Not practical (seconds) | Minutes possible |
| Extra topics | DLT only | Retry topics + DLT |

### Retry/DLT best practices

- Classify exceptions: **retry transient** (timeouts, 503, deadlocks); **don't retry** validation/deserialization errors.
- Keep handlers **idempotent**: retries re-run them.
- DLT records keep headers with exception details and original coordinates; monitor DLT size and alert.
- Provide a **reprocessing tool** to republish DLT records to the main topic after a fix (Q48).

## Q38. How do Kafka transactions support atomic writes and consume-transform-produce workflows?

### What transactions provide

A transactional producer can write to **multiple partitions/topics** and **commit consumer offsets**, all **atomically**: either all records become visible (and the offsets are committed), or none.

```text
consume from orders.placed (offset 500)
   -> transform
   -> produce to payments.requested and audit.log
   -> commit offset 501 for orders.placed
all in ONE transaction
```

### Mechanics

| Piece | Role |
|---|---|
| `transactional.id` | Stable ID per producer instance; enables **fencing** of zombie instances (an old producer with the same ID and older epoch is rejected) |
| Transaction coordinator | Broker managing the transaction state in `__transaction_state` |
| `beginTransaction` / `send` / `sendOffsetsToTransaction` / `commitTransaction` | API; abort on failure |
| Transaction markers | Commit/abort markers written to every involved partition |
| `isolation.level=read_committed` | Consumers only see committed records and skip aborted ones (default is `read_uncommitted`) |

### Plain Java

```java
producer.initTransactions();
while (running) {
    ConsumerRecords<String, Order> records = consumer.poll(Duration.ofMillis(500));
    producer.beginTransaction();
    try {
        for (var r : records) {
            producer.send(new ProducerRecord<>("payments.requested",
                    r.key(), toPayment(r.value())));
        }
        producer.sendOffsetsToTransaction(nextOffsets(records), consumer.groupMetadata());
        producer.commitTransaction();
    } catch (ProducerFencedException e) {
        producer.close(); break;                       // another instance took over
    } catch (KafkaException e) {
        producer.abortTransaction();  // records hidden; offsets not committed
        rewindToLastCommitted(consumer);
    }
}
```

### Spring Kafka

```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: payment-tx-
    consumer:
      isolation-level: read_committed
```

With a transaction id prefix, Boot configures a `KafkaTransactionManager`; the listener container starts a transaction before calling the listener, and `KafkaTemplate.send(...)` inside the listener joins it. The container sends the consumed offsets to the transaction and commits it after the listener returns (or aborts on an exception, so records are redelivered).

### Kafka Streams

`processing.guarantee=exactly_once_v2` does all this automatically, including state store changelogs.

### Limits

- Exactly-once covers **Kafka reads and writes only**; a database write or HTTP call inside the transaction isn't rolled back by an abort (Q51).
- Transactions add latency (commit markers, coordinator round trips): batch several records per transaction.
- Consumers must use `read_committed`, and they're held back by the **last stable offset** if a transaction stays open (transaction timeout `transaction.timeout.ms`, default 60 s).

# Part 3: Advanced and Scenario-Based Questions

## Q39. A consumer processes a message successfully but crashes before committing its offset. What happens after restart, and how would you prevent duplicate business effects?

### What happens

```text
poll -> record offset 500 (OrderPlaced order-42) -> charge payment (done) -> CRASH
committed offset still 500
restart (or another consumer after rebalance) resumes at 500 -> processes order-42 AGAIN
```

This is standard **at-least-once** behaviour: no loss, but a **duplicate**. Without protection, the customer could be charged twice.

### Preventing duplicate effects

| Technique | How |
|---|---|
| **Inbox / processed-message table** | In the same DB transaction as the business change, insert `(consumer, eventId)` with a primary key; if it already exists, skip (File 19, Q28) |
| **Natural idempotency** | `INSERT ... ON CONFLICT DO NOTHING` on a business key (`payment.order_id UNIQUE`); state-machine updates (`WHERE status='PENDING'`) |
| **Store offsets with the data** | Save the consumed offset in the same DB transaction as the result; on partition assignment, `seek()` to the stored offset. Exactly-once effects for a single DB sink |
| **Idempotency keys on external calls** | Pass `eventId`/`orderId` as the PSP's idempotency key, so a second call returns the original result |
| **Version checks** | Apply an event only if `event.version > entity.version` |
| **Kafka transactions** | If the "effect" is producing to Kafka, consume-transform-produce transactions make offsets and outputs atomic (Q38) |

### Example: dedupe with JDBC in one transaction

```java
@KafkaListener(topics = "orders.placed", groupId = "payment-service")
@Transactional                                          // DB transaction (JPA/JDBC)
public void on(ConsumerRecord<String, OrderPlaced> rec) {
    String eventId = header(rec, "eventId");
    // INSERT ... ON CONFLICT
    if (inbox.alreadyProcessed("payment-service", eventId)) return;
    paymentService.createPayment(rec.value());          // also idempotent by orderId
}
```

Reduce, but don't rely on, smaller windows (commit per record): the window can't be closed completely, so **design for duplicates**.

## Q40. A consumer commits an offset before completing processing and then crashes. What processing guarantee has been compromised?

### What happens

```text
poll -> record offset 500 -> COMMIT 501 -> start processing -> CRASH
restart resumes at 501 -> record 500 is never processed
```

The **at-least-once** guarantee is broken: this is **at-most-once** behaviour, and the record is **lost** for that consumer group (it's still in the topic, but the group has moved past it).

### Common causes

- `enable.auto.commit=true` with processing handed off to **another thread/executor**: the next `poll()` auto-commits offsets of records still being processed.
- Manual commit placed before the business logic.
- `@Async` work started from a listener with `AckMode.RECORD`/`BATCH`: the listener returns immediately, so the container commits.
- Spring Kafka `MANUAL` ack called early.
- Batch listeners that commit the whole batch even though part of it failed.

### Fixing it

1. Commit **after** processing succeeds (Spring Kafka default behaviour with synchronous listeners).
2. If processing is asynchronous, track completion per offset and commit only the **highest contiguous completed offset** per partition (or use the Confluent Parallel Consumer, which does this).
3. In batch listeners, use `BatchListenerFailedException` to tell the error handler which record failed, so offsets of earlier records are committed and the failed one is retried.
4. **Recovery for lost records**: identify the window (logs, metrics, timestamps), and replay it by resetting the group's offsets or with a one-off consumer, relying on idempotent processing so already-processed records aren't duplicated.

## Q41. Consumers appear healthy, but lag keeps increasing. How would you identify the bottleneck and improve throughput?

### Step 1: Characterise the lag

- **All partitions or a few?** Few → hot partition, poison record, or one slow consumer instance (Q43, Q48). All → overall capacity problem.
- **Production rate vs consumption rate**: did input increase (sale, replay upstream), or did processing slow down?
- **Rebalances**: frequent rebalances stall consumption (Q47).

### Step 2: Find where time goes

| Check | Tool |
|---|---|
| Processing time per record/batch | Listener timers (Micrometer `spring.kafka.listener` observations), traces |
| Downstream latency | DB query times, HTTP client metrics (a slow DB or API is the most common cause) |
| Consumer fetch metrics | `fetch-latency-avg`, `records-per-request-avg`, `bytes-consumed-rate`, `fetch-throttle-time` |
| CPU/GC/memory of consumer pods | JVM metrics; CPU throttling in Kubernetes |
| Commit overhead | Synchronous commit per record at high volume |
| Error handling | Retries with backoff silently consuming time; records repeatedly failing |
| Broker side | Broker request queue time, disk, network; quotas throttling the client |

### Step 3: Improve throughput

| Bottleneck | Fix |
|---|---|
| Too few consumers | Increase consumers up to the partition count (`concurrency`, more pods) |
| Too few partitions | Add partitions (mind key remapping), or parallelise per key within a partition (Parallel Consumer) |
| Slow per-record I/O | **Batch** work: batch listeners, bulk DB inserts/upserts, bulk API calls; cache lookups |
| Sequential external calls | Asynchronous/parallel calls per batch, keeping per-key ordering if needed |
| Small fetches | Raise `max.poll.records`, `fetch.min.bytes`, `fetch.max.wait.ms`, `max.partition.fetch.bytes` |
| Commit overhead | `AckMode.BATCH` or time-based commits; async commits |
| Deserialization cost | More efficient formats (Avro/Protobuf), avoid per-record reflection-heavy mapping |
| Downstream saturation | Scale or optimise the DB/API; adding consumers won't help if the DB is the limit |

### Example

Lag grew during a sale: each record did one `INSERT` and one HTTP call to the loyalty service (40 ms). Switching to a batch listener with JDBC batch upserts and a bulk loyalty endpoint raised throughput from 25 to 900 records/s per consumer.

## Q42. Kafka reports zero consumer lag, but users still experience delayed processing. What would you investigate?

Zero lag only means the **group committed offsets close to the log end**. It says nothing about what happens before the record is produced or after the offset is committed.

### Before Kafka

| Possible delay | Check |
|---|---|
| **Producer batching/buffering** | `linger.ms` very high, `buffer.memory` full, `record-queue-time-avg` |
| Producer retries/slow acks | `request-latency-avg`, broker produce latency, `min.insync.replicas` waits |
| **Outbox relay delay** | Poll interval, backlog in the outbox table, relay stopped on some instance |
| CDC connector lag | Debezium/Connect lag (replication slot lag in PostgreSQL) |
| Upstream service queuing events | Its own queues/schedulers |

### After the commit (most common)

| Possible delay | Check |
|---|---|
| **Asynchronous hand-off** | Listener puts work in an executor/queue and returns; offsets are committed immediately while an internal queue grows (also a data loss risk on crash, Q40) |
| Retry topics | Records failing and waiting in `-retry-N` topics with long backoffs: lag of the **retry topic groups** |
| DLT | Records parked in a DLT without anyone noticing |
| Downstream systems | Notification provider queues, email delays, search index refresh interval, cache TTLs |
| Consumer **skipping** records | Errors swallowed (error handler logs and skips), so the effect never happens |

### In Kafka, but not shown by lag

- **Transactions**: `read_committed` consumers wait for open transactions (LSO behind HWM).
- Lag measured on the wrong group or topic (a different environment, an old group ID).
- Producer-side **timestamps**: measure **end-to-end latency** (now − record timestamp at consumption) instead of offset lag.

### How to make it visible

End-to-end tracing (trace context in Kafka headers through producer, consumer and downstream calls), event-time vs processing-time histograms, internal queue size metrics, retry/DLT topic lag, and synthetic canary events.

## Q43. One partition receives significantly more traffic than others. How would you diagnose and address the imbalance?

### Diagnose

1. **Confirm**: per-partition metrics: bytes-in/messages-in per partition (`kafka-log-dirs`, JMX `Partition` metrics, `kafka-consumer-groups --describe` lag per partition, monitoring UIs).
2. **Inspect keys**: sample records from the hot partition and count keys (a consumer reading that partition only, or ksqlDB/stream processor aggregating counts per key). Typical findings: one huge tenant/customer, a default or `null`-like key value ("unknown", "0"), a low-cardinality key (country, status).
3. **Check the producer**: custom partitioner bugs, explicit partition numbers in code, keyless producers with bad partitioner settings, recent partition count changes.
4. **Check consumers**: a partition may look hot because its consumer is slow (one bad pod) rather than because it gets more data.

### Fixes

| Cause | Fix |
|---|---|
| Low-cardinality key | Choose a key with more distinct values (orderId instead of country) |
| One very large key ("whale" tenant) | **Key salting**: `tenantId + "-" + (hash(orderId) % N)` spreads it over N partitions, accepting ordering only per sub-key; or a dedicated topic for the big tenant |
| Default/placeholder keys | Fix the producer to send real keys or no key |
| Ordering needed only per sub-entity | Key by the narrower entity (order instead of customer) |
| Consumer side: hot partition can't be split | Process the hot partition with in-partition parallelism per key (Parallel Consumer), or dedicated, more powerful consumers |
| Broker-level imbalance (leaders concentrated) | Preferred leader election, partition reassignment, Cruise Control |

### Trade-off to state

Spreading a key over more partitions **breaks strict ordering** for that key: decide which ordering the business actually needs.

## Q44. How would you preserve processing order for all events belonging to the same customer or order while scaling consumers?

### The core technique: key by the entity

```text
key = customerId
all events of customer C-77 -> same partition (hash(C-77) % 24 = 9)
partition 9 is consumed by exactly one consumer in the group -> in order
```

Scaling: add partitions/consumers; each partition still has one consumer, so per-key order is preserved while different customers are processed in parallel.

### Rules to keep the guarantee

| Rule | Why |
|---|---|
| **Stable partition count** for keyed topics | Adding partitions remaps keys; if needed, do it while consumers drain, or create a new topic and migrate |
| **Idempotent producer** (default) | Retries can't reorder records |
| **Single writer per key** where possible | Two services producing events for the same key may interleave unexpectedly |
| **No unordered parallelism in the consumer** | Thread pools processing records of one partition concurrently break order, unless you parallelise **by key** (Parallel Consumer `KEY` ordering, or per-key queues) |
| **Careful retries** | Blocking retries keep order; non-blocking retry topics break it (Q45) |
| **Rebalance safety** | Commit processed offsets before revocation; idempotent handling for the overlap (Q46) |
| **Version/sequence numbers in events** | Consumers can detect and reject out-of-order or stale events defensively |

### Scaling beyond partition count

When one partition's throughput is insufficient but per-key order is enough: **per-key parallel processing within a partition** (Confluent Parallel Consumer with key ordering) gives concurrency far beyond the partition count while keeping order per key.

## Q45. How can retries or moving failed records to another topic affect ordering, and how would you manage that trade-off?

### The effect

```text
Partition 3: E1(order-42 created)  E2(order-42 paid)  E3(order-42 shipped)
E1 fails -> sent to retry topic; consumer continues with E2, E3
E2/E3 processed before E1 -> "paid" for an order that doesn't exist yet locally
```

- **Blocking retries** (retry in place): order kept, but the whole partition stalls while the record is retried; a poison record blocks everything behind it.
- **Non-blocking retries / DLT**: throughput kept, but **order broken** for the failed key.

### Managing the trade-off

| Strategy | When |
|---|---|
| **Blocking retries with a short bounded backoff, then DLT** | Ordering matters and failures are rare/transient |
| **Non-blocking retry topics** | Events are independent (notifications, analytics) |
| **Park the key**: when an event fails, send it to retry **and** hold all later events of the same key (store them in a "parked" table/topic until the earlier one succeeds) | Ordering per key matters, but other keys must keep flowing |
| **Make consumers tolerant of out-of-order events** | Version numbers: ignore stale updates; buffer events whose prerequisites haven't arrived; state machines that accept events in any order (`paid` before `created` → create a placeholder) |
| **Use full-state events** (event-carried state with a version) | Out-of-order delivery just means "apply only if newer" |
| **Fail fast on non-retryable errors** | Validation errors go straight to the DLT; don't waste retry time |
| **Pause the partition** (`container.pause` per partition) on dependency outage | Avoid shuffling records into retry topics just because a DB is down; resume later |

### Interview answer pattern

"If per-order ordering matters, I'd use blocking retries with bounded exponential backoff for transient errors, send non-retryable records straight to the DLT, and pause the partition during dependency outages. Where events are independent I'd use `@RetryableTopic`. If I must keep other keys flowing while preserving order for the failed key, I'd park subsequent events of that key until the failed one is resolved, and make consumers version-aware."

## Q46. How would you prevent duplicate processing or unsafe offset commits when partitions are reassigned during a rebalance?

### The risks

- Consumer A has processed records 100–150 of P3 but hasn't committed; P3 moves to B → B reprocesses 100–150 (**duplicates**).
- Consumer A commits offsets for a partition it no longer owns → `CommitFailedException` (classic protocol), or worse with manual async processing, A's late work overlaps with B's.
- A "zombie" consumer (paused by GC beyond `max.poll.interval.ms`) continues processing after its partitions were reassigned.

### Measures

1. **Commit processed offsets in `onPartitionsRevoked`**: `ConsumerRebalanceListener` (Spring Kafka: `ConsumerAwareRebalanceListener`); the container commits pending offsets on revocation for most ack modes.
2. **Finish or abandon in-flight work before revocation completes**: with async processing, wait (bounded) for in-flight records of revoked partitions, then commit the highest contiguous completed offset; discard the rest so the new owner handles them.
3. **Cooperative / KIP-848 rebalancing**: only moved partitions are affected, so fewer duplicates and pauses.
4. **Static membership** (`group.instance.id`): rolling restarts don't trigger reassignments.
5. **Idempotent processing**: the final safety net, since some duplicates are unavoidable.
6. **Fencing for producers**: with transactions, the producer's epoch fences zombies so their outputs and offset commits are rejected (Kafka 2.5+ uses consumer group metadata in `sendOffsetsToTransaction` for this).
7. **Stored offsets in your DB**: on `onPartitionsAssigned`, seek to the offset stored atomically with your results; revocation timing then doesn't matter.
8. **Keep poll loops short** (`max.poll.records`, processing time) so consumers aren't kicked out mid-batch.

## Q47. A consumer group rebalances frequently during normal operation. What would you investigate, and how would you stabilize it?

### Investigate

| Suspect | Evidence | Fix |
|---|---|---|
| **`max.poll.interval.ms` exceeded** | Logs: "consumer poll timeout has expired… leaving the group"; long processing of large batches | Reduce `max.poll.records`, speed up processing, raise `max.poll.interval.ms` for known long work, move slow work out of the poll loop safely |
| **Session timeouts** (missed heartbeats) | Coordinator logs member expiry; long GC pauses; CPU throttling; network blips | Tune `session.timeout.ms` (default 45 s) and `heartbeat.interval.ms` (≈ 1/3 of session); fix GC/CPU limits |
| **Frequent deployments / autoscaling** | Rebalances correlate with pod restarts, HPA scaling up and down | **Static membership** (`group.instance.id` = pod name in a StatefulSet), cooperative rebalancing, autoscaling with stabilisation windows |
| **Liveness probes killing pods** | Kubernetes restarts during slow processing | Separate liveness from processing time |
| **Pattern subscriptions** | New topics matching `orders.*` created often | Explicit topic lists |
| **Many consumers joining one by one at startup** | Repeated rebalances during rollout | `group.initial.rebalance.delay.ms` (broker), cooperative protocol |
| Consumer exceptions recreating consumers | Listener container restarts after fatal errors | Fix the errors; error handler configuration |
| Coordinator broker instability | Broker logs, coordinator moves | Broker health |

### Stabilise

- Move to **cooperative rebalancing** or the **KIP-848 protocol** (Kafka 4.0+), which makes each rebalance incremental and less disruptive.
- Use **static membership** for pods that restart quickly.
- Monitor: rebalance rate (`rebalance-rate-per-hour`, `rebalance-latency-avg`), `last-poll-seconds-ago`, consumer join/leave events.

## Q48. A poison message repeatedly fails. How would you isolate it, retain diagnostic information, and safely reprocess it after a fix?

### Isolate

- **Deserialization failures**: `ErrorHandlingDeserializer` so the failure reaches the error handler instead of looping inside `poll()` (Q36).
- **Processing failures**: `DefaultErrorHandler` with bounded retries, then `DeadLetterPublishingRecoverer`; mark non-retryable exceptions so they go straight to the DLT.
- The partition then moves on; the poison record no longer blocks others.

### Retain diagnostic information

The DLT record should carry:

| Information | Source |
|---|---|
| Original **raw bytes** of key and value | Publish with a byte-array serializer, don't re-serialize |
| Original topic, partition, offset, timestamp | `kafka_dlt-original-topic`, `-partition`, `-offset`, `-timestamp` headers added by the recoverer |
| Exception class, message, stack trace | `kafka_dlt-exception-fqcn`, `-message`, `-stacktrace` headers |
| Consumer group, attempt count | Custom headers |
| Correlation/trace IDs | Original headers are preserved |

Also: log the failure with the coordinates (not necessarily the payload, if it contains personal data), increment a DLT metric, and alert.

### Safely reprocess after a fix

1. **Deploy the fix** (code or data correction).
2. **Inspect** DLT records (a small admin tool or Kafka UI) and decide per record: replay, edit, or discard (with audit).
3. **Replay** with a controlled tool: a consumer of the DLT that republishes records to the original topic (or a dedicated `*.replay` topic the service also consumes), keeping the original key so ordering per key is respected relative to new events, and adding a header like `replayed=true`.
4. **Idempotent processing** ensures records partly processed before failing aren't duplicated.
5. **Check ordering implications**: a replayed old event may now be older than the entity's current state; version checks make consumers ignore stale updates.
6. **Rate-limit replays** so a large DLT doesn't overwhelm downstream systems.
7. Keep DLT retention long enough (e.g. 14–30 days) for investigation.

## Q49. How would you evolve an event schema without breaking consumers that are deployed independently?

### Principles

1. **Backward-compatible changes by default**: new consumers can read old events, and **forward compatibility**: old consumers can read new events.
2. Consumers are **tolerant readers**: ignore unknown fields, use defaults for missing ones.
3. **Never** rename, remove a required field, or change a field's type/meaning in place.

### Safe vs breaking changes

| Safe (compatible) | Breaking |
|---|---|
| Add an **optional** field (with a default) | Remove or rename a field consumers use |
| Add a new event type | Change a field's type (`amount` string → number) |
| Deprecate a field but keep populating it | Change meaning/units (cents → euros) |
| Add enum values **if** consumers handle unknown values | Make an optional field required |

### Tools

- **Schema Registry** (Confluent, Apicurio, AWS Glue) with Avro, Protobuf or JSON Schema; set a compatibility mode per subject (`BACKWARD`, `FORWARD`, `FULL`, and `*_TRANSITIVE` variants). Producers can't register incompatible schemas, so breaking changes are caught at build/deploy time.
- CI checks: schema compatibility tests, consumer-driven contract tests.

### Process for a breaking change (expand/contract)

1. **Expand**: add the new field alongside the old (`amountMinor` + old `amount`), populate both.
2. Migrate consumers to the new field, deployed independently.
3. Verify no consumer reads the old field (monitoring, contract registry).
4. **Contract**: stop populating and remove the old field in a later version.
5. For truly incompatible models, publish a **new versioned event/topic** (`order.placed.v2`) and run both until all consumers migrate; or let an adapter translate v1 to v2.

### Versioning metadata

Include `eventType` and `schemaVersion` (or rely on the registry's schema ID in the payload header); keep events **immutable**: old events in the log must stay readable as long as they're retained (important for replay).

## Q50. How would you replay historical events without unintentionally repeating external actions such as payments or notifications?

### Risks

Replaying `OrderPlaced` from a month ago could re-charge customers, resend emails, or re-trigger shipments.

### Techniques

| Technique | How |
|---|---|
| **Separate state rebuild from side effects** | Design consumers as two parts: a **projection** (updates local state, safe to replay) and **side-effect handlers** (payments, emails) that act only on **new** decisions, not on every event |
| **Idempotency with durable records** | Side-effect handlers record what they did (`notification_sent(event_id)`, PSP idempotency keys); a replayed event finds the record and does nothing |
| **Replay mode flag** | Header `replay=true` or a dedicated replay consumer group/config that disables side effects (no emails, no external calls) |
| **Replay into a new consumer group** | New group (e.g. `search-indexer-v2`) reads from the beginning, while the live group continues; only projections subscribe in that group |
| **Time-based guards** | Ignore side effects for events older than X (e.g. don't send "order confirmed" emails for events older than 1 day), as a safety net |
| **Sandbox outputs** | During replay, route external calls to stubs or a dry-run mode; compare results |
| **Command vs event separation** | Payments triggered by explicit commands (`ChargePayment` with an ID) rather than by reacting to every `OrderPlaced`, so replaying events doesn't issue commands again |
| **Transactional outbox for commands** | Commands are produced once from a state change, not from replayed input |

### Operational procedure

1. Decide the purpose (rebuild a read model, fix a bug's effects, backfill a new service).
2. Use a separate group, reset offsets with `kafka-consumer-groups --reset-offsets --to-datetime ... --execute` on that group only.
3. Disable or guard side-effect handlers; throttle consumption.
4. Monitor and compare results (row counts, checksums) before switching traffic to the rebuilt model.

## Q51. What are the boundaries of Kafka's exactly-once semantics when processing also updates a database or calls an external API?

### What Kafka EOS covers

**Kafka to Kafka**: consuming records, producing output records, and committing consumer offsets atomically in one transaction (Kafka Streams `exactly_once_v2`, or transactional producer + `sendOffsetsToTransaction`). Consumers with `read_committed` see each output exactly once.

### What it doesn't cover

```text
consume E1 -> UPDATE db (commits) -> call PSP (charges) -> produce result -> commit Kafka tx
                                                     crash here -> Kafka tx aborts
restart: E1 consumed again -> DB updated again? PSP charged again?
```

| Side effect | Covered by Kafka transaction? |
|---|---|
| Records produced to Kafka | Yes (aborted records hidden from read_committed consumers) |
| Consumer offsets | Yes |
| **Database writes** | **No**: a DB commit isn't rolled back when the Kafka transaction aborts (and vice versa) |
| **HTTP/API calls, emails** | **No** |
| Consumers using `read_uncommitted` | No: they see aborted records |

Spring's "chained" Kafka + DB transaction managers only **synchronise** the two commits (one after the other); a crash between them still leaves one committed and the other not.

### How to get exactly-once **effects** with external systems

| Approach | How |
|---|---|
| **Idempotent writes to the DB** | Dedupe table / upsert keyed by event ID, in the same DB transaction as the change |
| **Store offsets in the DB** | Write results and offsets in one DB transaction; seek to stored offsets on assignment; Kafka commits become irrelevant |
| **Idempotency keys for APIs** | PSP and other APIs dedupe by key; a replay returns the original result |
| **Outbox for downstream events** | DB change + event in one DB transaction; relay produces to Kafka; consumers dedupe |
| **Kafka Connect sinks with idempotent modes** | JDBC sink upsert mode, Elasticsearch document IDs from keys |

### Summary sentence

"Kafka's exactly-once is exactly-once **within Kafka**. Once a database or external API is involved, you get at-least-once delivery, and you build exactly-once **effects** through idempotency, atomic offset storage, or outbox patterns."

## Q52. Under what configurations or failure conditions could acknowledged Kafka messages be lost?

| Condition | Why data is lost |
|---|---|
| **`acks=1`** and the leader fails before followers replicate | The new leader doesn't have the record |
| **`acks=0`** | No acknowledgement at all; failures are invisible |
| **`min.insync.replicas=1`** (default) with `acks=all` | If the ISR shrinks to only the leader, "all" means just the leader; its failure loses the record |
| **Replication factor 1** | Any disk/broker loss loses data |
| **Unclean leader election enabled** | An out-of-sync replica becomes leader; records only on the old leader are discarded (truncated) |
| **Correlated failures** with page-cache-only durability | All ISR brokers lose power before flushing to disk (same rack/zone, no rack awareness); Kafka relies on replication rather than fsync |
| **Retention/compaction** | Records deleted by retention before a slow consumer reads them (consumer-side "loss"); compaction removing older values by design |
| **Producer-side**: send not awaited/callback ignored | Application thinks it sent, but the send failed after `delivery.timeout.ms` (not acknowledged; often mistaken for loss) |
| **Consumer-side** commits before processing | Records skipped (Q40) |
| **`auto.offset.reset=latest`** for new/expired groups | Records produced before the group started are never read |
| Disk corruption or misconfigured storage (e.g. ephemeral volumes in Kubernetes without replication) | Data gone on pod reschedule |
| Topic deletion / misconfigured retention | Operational errors |

### Durable configuration

```text
Producer: acks=all, enable.idempotence=true, handle send failures (callback/future)
Topic:    replication.factor=3, min.insync.replicas=2, unclean.leader.election.enable=false
Brokers:  rack awareness across 3 AZs, persistent volumes, monitoring of URP/UnderMinIsr
Consumer: commit after processing, auto.offset.reset chosen deliberately, adequate retention
```

## Q53. A producer reports that an event was published, but the expected consumer never processes it. How would you investigate?

### 1. Confirm the record exists

- Get the **topic, partition and offset** from the producer's `RecordMetadata` (log it on success).
- Read it directly: `kafka-console-consumer --topic orders.placed --partition 5 --offset 1203 --max-messages 1` (or a Kafka UI).
- Check it wasn't written by an **aborted transaction** (a `read_committed` consumer skips it), or to a different cluster/environment (wrong bootstrap servers).

### 2. Is the consumer subscribed to the right place?

- Topic name (typos, `orders.placed` vs `order.placed`, environment prefixes), pattern subscription, regex not matching.
- Correct **cluster** and **group ID**.
- Is the partition assigned to anyone? `kafka-consumer-groups --describe --group payment-service` shows owners and committed offsets per partition; idle consumers or unassigned partitions are visible.

### 3. Did the group already pass the offset?

- Committed offset > record offset → the group "consumed" it. Then: was it **skipped**? Look for error-handler logs ("Backoff exhausted… skipping"), records sent to a **DLT**, or a filter (`RecordFilterStrategy`) discarding it.
- A new group with `auto.offset.reset=latest` started **after** the record was produced → it never saw it.
- Offsets reset accidentally by someone.

### 4. Was it processed but with no visible effect?

- Listener received it but the business logic ignored it (unknown event type, version mismatch, deserialized as `null` fields because of a schema mismatch, a tenant filter).
- Effect delayed in an internal async queue (Q42) or failed downstream silently.
- Wrong **consumer instance/version** (an old deployment still running in another namespace with the same group ID, consuming the records).

### 5. Was it deleted?

Retention (very short `retention.ms` on a test topic), compaction (a newer record with the same key replaced it; a tombstone).

### Tools

Distributed traces linking producer and consumer spans (missing consumer span = never consumed), consumer logs with partition/offset, DLT inspection, broker logs.

## Q54. How would you select partition count, replication factor, and consumer concurrency for a high-throughput workload?

### Partition count

1. **Target throughput** T (e.g. 200 MB/s or 400,000 msg/s at 500 bytes) including growth for 1–2 years and peak factor.
2. **Per-partition throughput** measured, not guessed: producer per-partition throughput P (often 10–50 MB/s) and **consumer processing throughput per partition** C (usually the real limit: e.g. 2,000 msg/s with DB writes).
3. `partitions ≥ max(T / P, T / C)`, then add headroom.

```text
Peak 60,000 msg/s; one consumer thread processes 1,500 msg/s
-> 60,000 / 1,500 = 40 consumers needed -> at least 40 partitions
-> with 1.5x growth headroom: 60 partitions (choose a number with many divisors: 48 or 60)
```

Other factors: number of keys and skew (enough distinct keys to spread load), ordering needs, and costs of too many partitions (per-partition memory in clients, file handles, longer failover, controller load: KRaft handles far more than ZooKeeper did, but thousands of partitions per topic are rarely needed). Because increasing partitions later remaps keys, **over-provision moderately upfront** for keyed topics.

### Replication factor

- **RF=3** for production data, spread across 3 racks/AZs, with `min.insync.replicas=2` and `acks=all`.
- RF=2 tolerates one failure but then blocks writes (with min ISR 2) or risks loss (min ISR 1); RF=1 only for disposable data.
- Cost: storage and network × RF (cross-AZ replication traffic can be a significant cloud cost; follower fetching reduces consumer cross-AZ traffic).

### Consumer concurrency

- Total consumers in a group (pods × `concurrency`) **≤ partitions**; equal for maximum parallelism, or partitions as a multiple of consumers for even distribution (60 partitions, 12 pods × 5 threads).
- Size by processing rate per consumer and downstream capacity: 40 consumers each writing to the DB need DB connections and capacity for 60,000 writes/s.
- Use **batch listeners** and bulk writes to raise per-consumer throughput before adding more consumers.
- Leave headroom for **catch-up** after outages: consumers should process at least 2–3× the normal rate to drain lag in reasonable time.

### Validate

Load test with production-like message sizes, keys and processing (`kafka-producer-perf-test`, `kafka-consumer-perf-test`, plus your own consumer), watching end-to-end latency, lag, broker CPU/disk/network, and failure scenarios (broker down, rebalance during load).

## Q55. How would you design an Order → Payment → Inventory event flow, including event contracts, consumer groups, ordering, retries, and recovery?

### Step 1: Clarify requirements

- **Business flow**:
  - Customer places an order.
  - Payment is authorised.
  - Stock is reserved.
  - Order is confirmed.
  - Notifications and analytics react to the outcome.
- **Failure rules**:
  - Payment declined → order rejected.
  - Stock unavailable after payment → payment voided/refunded and order rejected.
- **Guarantees**:
  - No lost events.
  - No double charges or double reservations.
  - Per-order events processed in order.
  - Every order reaches a final state or is flagged.
- **Non-functional**:
  - 3,000 orders/min at peak (50/s), bursts of 5× during flash sales.
  - End-to-end confirmation p95 < 5 s.
  - Services deploy independently.
  - Replay must be possible for read models.

### Step 2: Estimate scale

- 50 orders/s normal, 250/s burst; ~8 events per order (placed, payment requested/authorised, stock requested/reserved, confirmed, plus failures) → up to ~2,000 events/s at burst.
- Event size ~1 KB → 2 MB/s: small for Kafka; partitioning is driven by **consumer parallelism** and ordering, not raw throughput.
- Payment consumer limited by PSP latency (~300 ms per call) → ~3 calls/s per sequential consumer thread; 250 orders/s burst needs ~80 in flight → asynchronous PSP calls per partition or 24+ partitions with per-key parallelism.
- Retention: 7 days for command/event topics (replay window), longer (30 days) for DLTs; compacted topics for current order status.
- **What this tells us:** 24 partitions per main topic give room for consumer parallelism and growth; payment needs concurrency beyond one call at a time per partition while keeping per-order ordering; idempotency and recovery are the hard parts.

### Step 3: High-level design

```text
                       (outbox + relay / Debezium)
Order service --------> orders.events      key=orderId  (OrderPlaced, OrderConfirmed,
 (orchestrator,                                          OrderRejected)
  saga state)  --------> payment.commands   key=orderId  (AuthorizePayment, VoidPayment)
               --------> inventory.commands key=orderId  (ReserveStock, ReleaseStock)

Payment service   consumes payment.commands   (group payment-service)
                  publishes payment.events    (PaymentAuthorized / PaymentDeclined / Voided)
Inventory service consumes inventory.commands (group inventory-service)
                  publishes inventory.events  (StockReserved / StockUnavailable / Released)
Order service     consumes payment.events + inventory.events (group order-saga)
Notification, analytics, search: consume orders.events with their own groups
Each consumer: retry (blocking, bounded) -> <topic>.<group>.DLT
```

### Step 4: Deep dive

**Why orchestration with commands plus events**

The order service owns the workflow state (Q26 in File 19) and decides the next step: payment first (authorise only; capture on confirmation), then stock. Payment and Inventory don't know about each other. Outcome events (`OrderConfirmed`) are published for anyone else to react to (choreography at the edges).

**Event contract (envelope + payload, Avro or JSON Schema in a registry)**

```json
{
  "eventId": "0b8f3c3e-...",          // unique; consumers dedupe on it
  "eventType": "PaymentAuthorized",
  "schemaVersion": 3,
  "occurredAt": "2026-12-10T09:30:12.512Z",
  "orderId": "ORD-10042",            // also the Kafka key
  "sagaId": "6f1d...",
  "causationId": "c1a2...",          // eventId of the command that caused this
  "correlationId": "req-77ab...",    // trace across the flow
  "payload": { "paymentId": "PAY-991", "amount": "59.90", "currency": "EUR",
               "pspReference": "psp_8812" }
}
```

Contract rules:

- Backward and forward compatible evolution enforced by the registry (`BACKWARD_TRANSITIVE` for events).
- Monetary amounts as decimal strings + currency.
- Commands are owned by the receiving service's team; events by the publishing team.
- Every topic documented (AsyncAPI) with owner, key, retention and consumers.

**Topics and consumer groups**

| Topic | Key | Partitions / RF | Producers | Consumer groups |
|---|---|---|---|---|
| `orders.events` | orderId | 24 / 3 | Order (outbox) | notification, analytics, search, loyalty |
| `payment.commands` | orderId | 24 / 3 | Order | payment-service |
| `payment.events` | orderId | 24 / 3 | Payment (outbox) | order-saga |
| `inventory.commands` | orderId | 24 / 3 | Order | inventory-service |
| `inventory.events` | orderId | 24 / 3 | Inventory (outbox) | order-saga |
| `*.DLT` per consumer group | original key | 24 / 3 | error handlers | ops tooling |

All topics: `min.insync.replicas=2`; producers `acks=all`, idempotent; consumers `read_committed` if producers use transactions.

**Ordering**

- Key = `orderId` everywhere, so all messages for an order are in one partition of each topic and are processed in sequence by one consumer.
- The saga state machine ignores replies that don't match the current state (stale or duplicate) and handles late replies explicitly (e.g. `PaymentAuthorized` arriving after a timeout-triggered rejection → issue `VoidPayment`).
- Payment uses **per-key parallelism within a partition** (Confluent Parallel Consumer with KEY ordering) to keep many PSP calls in flight while preserving per-order order.

**Idempotency**

- Every producer writes through an **outbox** in the same DB transaction as its state change; the relay publishes with `eventId` headers.
- Every consumer keeps an **inbox** `(group, eventId)` in its DB transaction.
- Payment uses `sagaId` as the **PSP idempotency key**; Inventory has `reservation(order_id UNIQUE)`.

**Retries and DLT**

| Failure | Handling |
|---|---|
| Transient (DB deadlock, PSP 503, timeout) | Blocking retry with exponential backoff (e.g. 0.5 s → 8 s, 5 attempts), keeping order |
| Dependency outage (PSP down for minutes) | Circuit breaker opens → **pause the container's partitions** and resume periodically, instead of flooding DLTs |
| Non-retryable (validation, deserialization) | Straight to the group's DLT with full diagnostic headers; saga times out and rejects the order |
| Business failure (declined, out of stock) | Not an error: normal reply event (`PaymentDeclined`, `StockUnavailable`) |

**Timeouts and recovery**

- The saga table has `step_deadline`; a scheduler (with `SKIP LOCKED`) resends the current command (idempotent) up to N times, then compensates (void payment, reject order).
- **DLT replay tool**: after a fix, republish DLT records to the source topic with the original key and a `replayed` header; idempotency makes it safe.
- **Read model rebuilds**: search and analytics replay `orders.events` from the beginning with a new consumer group; side-effect consumers (notifications) are never reset, and also dedupe by `eventId`.
- **Reconciliation jobs**: orders stuck in non-final states > 15 min; payments authorised without a confirmed order (auto-void after 1 hour); nightly PSP settlement vs payment table.
- **Broker failure**: RF=3, min ISR 2 across 3 AZs; producers retry transparently; outbox rows wait if Kafka is fully unavailable, so no order loses its events.

**Observability**

Trace context propagated in Kafka headers (Micrometer observation enabled on templates and listeners); metrics per topic/group: lag (records and time), DLT counts, saga states, time-to-confirmation histogram; alerts on DLT > 0, sagas stuck, lag time > 60 s.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Orchestration in Order | Clear state, timeouts, compensation in one place | Order service coupled to the commands of Payment and Inventory |
| Payment before stock | Avoids holding stock for unpaid orders | Must void payment when stock is gone (customer sees an authorisation briefly) |
| Authorise then capture | Easy compensation (void) | Two PSP calls; capture step to manage |
| Key = orderId | Per-order ordering, even load | No ordering across orders (not needed) |
| Blocking retries + pause on outage | Ordering preserved, no DLT floods | Partition throughput stalls during failures |
| Outbox + inbox everywhere | No loss, no double effects | Extra tables, relay operations, cleanup jobs |
| Command topics per service | Clear ownership and access control | More topics to manage |

**Bottlenecks**: PSP latency (per-key parallelism, async client), hot keys are unlikely (orderId is high-cardinality), flash-sale bursts (Kafka absorbs them; consumers scale to 24 per group; inventory DB row contention on popular SKUs: use atomic conditional updates and short transactions).

### Before/after: how an answer sounds

**Before**

> "Order publishes an event to Kafka, Payment listens and charges, then publishes an event, Inventory listens and reserves stock. If something fails we send it to a dead-letter queue."

**After**

> "Order orchestrates the saga and sends commands to Payment and Inventory; every message is keyed by orderId so each order is processed in sequence. All producers use an outbox and all consumers an inbox, so delivery is at-least-once but effects happen once; the PSP gets the saga ID as its idempotency key. Contracts live in a schema registry with backward-compatible evolution. Transient failures get bounded blocking retries, dependency outages pause partitions, non-retryable records go to a per-group DLT with a replay tool, and a deadline scanner plus reconciliation jobs make sure every order ends confirmed, rejected or flagged."

### Remember this

**In event flows, Kafka gives you durable ordered delivery; correctness comes from keys, idempotency and explicit recovery paths that you design.**

### Quick self-check

During a flash sale, the payment service is redeployed and its partitions are rebalanced while PSP calls are in flight. How does the design avoid double charges?

*(Answer: In-flight records whose offsets weren't committed are redelivered to the new owner. Its inbox check sees no completed processing, so it calls the PSP again with the same saga ID as idempotency key. The PSP returns the original authorisation instead of charging again, and the reply event is deduplicated by the order service's inbox.)*
