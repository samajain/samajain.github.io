---
title: "Message Queues vs Event Streams"
date: 2024-12-04T20:25:00-05:00
slug: message-queues-vs-event-streams
excerpt: "Queue-based brokers like RabbitMQ and SQS versus log-based streams like Kafka: how acknowledgements, offsets, retention, replay, consumer groups and ordering differ, where each one breaks, and how to choose for payment jobs, ledger events and order flows."
categories:
  - system-design
tags:
  - system-design
  - messaging
  - kafka
  - architecture
series: system-design-fundamentals
series_part: 14
---

{% include series.html %}

"We'll put a queue in between" is one of the most common sentences in system design. It's also ambiguous, because "queue" covers two quite different kinds of system.

A **message queue** like RabbitMQ or Amazon SQS hands each message to a consumer, waits for an acknowledgement, and then forgets it. An **event stream** like Apache Kafka or Amazon Kinesis appends each event to a durable log, and consumers read through the log at their own pace, as many times as they like.

Both decouple producers from consumers. Both absorb bursts. But they differ in how they handle ordering, replay, scaling and failure, and picking the wrong one leads to awkward workarounds for years.

In the [event-driven systems post](/2024/resilient-event-driven-systems-with-go/), we focused on how to build reliable consumers. This post steps back to the brokers themselves: how the two models work, how they differ, and how to choose.

## 1. The Queue Model

A message queue is a buffer of work items.

```text
Producer ──► [ m5 | m4 | m3 | m2 | m1 ] ──► Consumer A
                                       └──► Consumer B
                                       └──► Consumer C
```

- Producers send messages to a queue.
- The broker delivers each message to **one** of the consumers subscribed to that queue (the competing consumers pattern).
- The consumer processes it and **acknowledges** it.
- Once acknowledged, the message is deleted.
- If the consumer crashes or doesn't acknowledge within a timeout, the message becomes available again and is redelivered.

Key properties:

- **Per-message acknowledgement.** Each message succeeds or fails on its own. A slow or failing message doesn't block others.
- **Easy horizontal scaling.** Add consumers and they share the work automatically, up to whatever the broker can deliver.
- **Messages are transient.** After acknowledgement, they're gone. There's no replay.
- **Routing.** RabbitMQ in particular has rich routing: exchanges, topics, headers, fan-out to multiple queues.
- **Delayed and dead-letter handling** are usually built in: delayed redelivery, maximum receive counts, dead-letter queues.

In SQS, the timeout is called the **visibility timeout**: when a consumer receives a message, it's hidden from other consumers for that period. If the consumer doesn't delete it in time, it reappears. If processing can take longer than the timeout, the consumer must extend it, or the message will be processed twice in parallel.

## 2. The Log Model

An event stream is an append-only, partitioned log.

```text
Topic: payments (3 partitions)

Partition 0: [e0][e1][e2][e3][e4][e5] ──►
                       ^ consumer group "ledger" offset
                               ^ consumer group "notifications" offset

Partition 1: [e0][e1][e2][e3] ──►
Partition 2: [e0][e1][e2][e3][e4] ──►
```

- Producers append events to a **topic**, which is split into **partitions**.
- Each event within a partition has a sequential **offset**.
- Events are **retained** for a configured time or size (days, weeks, or forever with compaction or tiered storage), regardless of whether anyone has read them.
- Consumers track **their own position** (offset) in each partition.
- Multiple independent **consumer groups** can each read the entire stream.
- Within a group, each partition is assigned to exactly one consumer at a time.

Key properties:

- **Ordering within a partition.** Events with the same key go to the same partition and are read in order.
- **Replay.** A consumer can reset its offset and reprocess history, for example to rebuild a read model or recover from a bug.
- **Many readers, one write.** Adding a new consumer group doesn't affect producers or other consumers.
- **Parallelism is bounded by partitions.** A group with 12 partitions can have at most 12 active consumers. A 13th sits idle.
- **Acknowledgement is positional.** Committing offset 42 means "everything up to 42 is done." There's no per-message ack.

## 3. Head-to-Head

| | Message queue | Event stream (log) |
|---|---|---|
| Unit of work | Message, deleted after ack | Event, retained after reading |
| Acknowledgement | Per message | Offset per partition |
| Replay | No (or limited) | Yes, within retention |
| Multiple independent readers | Needs fan-out to separate queues | Built in (consumer groups) |
| Ordering | Usually none; FIFO variants per group | Per partition, by key |
| Scaling consumers | Add consumers freely | Limited by partition count |
| Slow message impact | Affects only that message | Blocks its partition (head-of-line) |
| Retry / delay / DLQ | Usually built in | Build it yourself (retry topics) |
| Typical throughput | High | Very high (sequential I/O, batching) |
| Examples | RabbitMQ, SQS, ActiveMQ | Kafka, Kinesis, Pulsar, Redpanda |

## 4. Ordering

Ordering is often the deciding factor.

**Standard queues don't guarantee order.** With competing consumers, two messages for the same payment can be processed by different consumers at the same time, and finish in either order. Even SQS standard queues can deliver out of order.

Some queues offer ordered variants. SQS FIFO queues, for example, preserve order within a **message group ID**, and deliver messages for a given group to one consumer at a time. This works well, within throughput limits per group.

**Logs preserve order within a partition.** If all events for account 42 use `account_id` as the key, they land in one partition and are consumed in order by one consumer. This is the natural fit for state machines, like an order moving through `placed → partially_filled → filled`, or a payment moving through `authorized → captured → refunded`.

The catch is **head-of-line blocking.** If one event can't be processed, the consumer either retries it (blocking everything behind it in that partition) or skips it (breaking order for that key). In a queue, a poison message only delays itself. In a log, it can stall thousands of unrelated keys that happen to share its partition.

A common pattern is to move a failing event to a retry topic and track the key as "blocked" so later events for **that key only** are parked until the failed one is resolved. It works, but you're building infrastructure a queue gives you for free.

## 5. Delivery Semantics

Both models usually provide **at-least-once** delivery in practice. They differ in where duplicates come from.

**Queues:** a message is redelivered if the consumer doesn't acknowledge it in time: because it crashed, because processing exceeded the visibility timeout, or because the ack was lost.

**Logs:** what gets reprocessed depends on when the consumer commits its offset.

```go
// At-least-once: process first, then commit.
// A crash between the two reprocesses the batch.
for {
    batch, err := consumer.Poll(ctx)
    if err != nil {
        return err
    }

    for _, ev := range batch {
        if err := handle(ctx, ev); err != nil {
            return err // don't commit; the batch will be redelivered
        }
    }

    if err := consumer.Commit(ctx, batch.LastOffset()); err != nil {
        return err
    }
}
```

Committing **before** processing gives at-most-once: a crash after the commit loses the batch. Committing **after** gives at-least-once: a crash before the commit reprocesses it. Also note that a batch-level commit means a crash reprocesses the **whole batch**, not just the event that was in flight.

Either way, the consumer has to be idempotent, as we covered in the event-driven post. Kafka's transactional features can make a consume-transform-produce pipeline within Kafka effectively exactly-once, but as soon as the consumer writes to a database or calls an external API, idempotency is back in your hands.

## 6. Retention and Replay

Replay is the log model's superpower, and it changes how systems are built.

With a log, you can:

- **Add a new consumer** months later and have it build its state from history.
- **Fix a bug** in a consumer, reset its offset, and reprocess affected events.
- **Rebuild a read model** (a search index, a cache, a reporting table) from scratch.
- **Audit** what happened, in order, using the event history.

For a payments platform, being able to replay every `charge.succeeded` event from the last 30 days into a new reconciliation service, without asking any upstream team for a backfill, is enormously valuable.

But replay has costs:

- Consumers must handle reprocessing safely; replaying `send_email` events sends emails again.
- Retention costs storage, and long retention of sensitive data has compliance implications. Personal or payment data in an event log may need encryption, masking or deletion strategies.
- Schemas evolve. A consumer replaying year-old events must still understand them. Schema registries and compatibility rules (adding optional fields only, never repurposing fields) become important.

**Log compaction** is a useful variation: instead of deleting old events by time, the log keeps the **latest event per key**. A compacted topic of account settings always holds the current settings for every account, making it a durable, replayable snapshot.

## 7. Scaling and Partition Planning

Queues scale consumers easily: add more consumers, and they pull more messages.

Logs scale through partitions, and partition count is a decision you have to make upfront:

- **Too few partitions** limit consumer parallelism. If processing an event takes 20 ms and you have 6 partitions, a consumer group can process at most about 300 events per second.
- **Too many partitions** increase broker overhead, end-to-end latency and rebalance times.
- **Adding partitions later** changes which partition a key maps to (it's hash-based), which breaks per-key ordering for keys that move. Plan partition counts for expected growth.

Consumer group **rebalances** are another log-specific cost. When consumers join or leave, partitions are reassigned, and processing on affected partitions pauses. Frequent deploys or unstable consumers can cause repeated rebalances. Cooperative rebalancing protocols reduce the impact, but it's worth monitoring.

## 8. Choosing

**Use a message queue when:**

- Messages are **independent tasks**: send this email, generate this PDF, deliver this webhook.
- You want **per-message** retries, delays and dead-lettering.
- Order doesn't matter, or matters only within small groups.
- Each message is handled by one consumer type, and doesn't need to be replayed.

**Use an event stream when:**

- Events are **facts** that multiple independent consumers care about: `payment.captured` feeding the ledger, notifications, analytics and fraud.
- **Ordering per entity** matters.
- **Replay** is valuable: rebuilding state, onboarding new consumers, recovering from bugs.
- Throughput is very high and sequential, batched I/O pays off.

Many platforms use both:

```text
Payments Service
      |
      | publishes facts
      v
 [ Kafka: payment-events ] ──► Ledger consumer
                           ──► Fraud consumer
                           ──► Analytics consumer
                           ──► Webhook dispatcher
                                     |
                                     | one task per delivery
                                     v
                           [ SQS: webhook-deliveries ] ──► Delivery workers
                                                            (per-message retries,
                                                             backoff, DLQ)
```

The stream carries the facts. The queue carries the work. Webhook delivery to thousands of merchant endpoints is a classic queue workload: each delivery is independent, needs its own retry schedule, and one slow merchant must not block anyone else.

## Conclusion

"Queue" covers two different models:

- **Message queues** distribute independent tasks, with per-message acknowledgement, easy scaling and built-in retries, but no replay and weak ordering.
- **Event streams** retain an ordered, partitioned log that many consumers can read and replay independently, at the cost of partition planning, head-of-line blocking and building retry infrastructure yourself.

The question to ask is: **is this a task to be done, or a fact that happened?** Tasks fit queues. Facts fit logs. Most serious systems have both.

### What's next?

In Part 15, the final part of this series, we'll look at the layer in front of all our services:

**API Gateways, Proxies and Service Discovery**

We'll look at forward and reverse proxies, what belongs in an API gateway, how services find each other, and where cross-cutting concerns like authentication, rate limiting and idempotency should live.

---

*Further reading:*

- [Jay Kreps: The Log, What Every Software Engineer Should Know About Real-time Data's Unifying Abstraction](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
- [Apache Kafka Documentation: Design](https://kafka.apache.org/documentation/#design)
- [Amazon SQS Developer Guide: Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [RabbitMQ: Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
