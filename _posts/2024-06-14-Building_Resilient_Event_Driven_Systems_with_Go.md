---
title: "Building Resilient Event-Driven Systems with Go"
date: 2024-06-14T10:00:00-04:00
slug: resilient-event-driven-systems-with-go
excerpt: "Consumers that survive production: bounded concurrency, delivery semantics, idempotency, retries with backoff, dead-letter queues, the transactional outbox, per-key ordering, backpressure, graceful shutdown and observability."
categories:
  - go
tags:
  - go
  - concurrency
  - distributed-systems
  - architecture
  - fault-tolerance
featured: true
series: go-concurrency
series_part: 8
---

{% include series.html %}

Event-driven architecture makes it possible to build systems that scale independently, absorb traffic spikes, and process work asynchronously.

But introducing asynchronous processing also introduces a different class of problems: duplicate messages, partial failures, retry storms, consumer lag, ordering guarantees, and graceful shutdown.

A message broker can provide reliable delivery mechanisms, but it cannot make application-level processing automatically reliable.

Building resilient event-driven systems requires deliberate decisions around concurrency, delivery semantics, backpressure, failure handling, and observability.

Let's explore how to approach these problems using Go.

## 1. Understand the Event-Driven Processing Model

In a synchronous system, a request typically waits for downstream operations to complete.

In an event-driven system, the producer publishes an event and the consumer processes it independently.

A simplified architecture looks like this:

```text
        Producer
            |
            v
       Event Broker
            |
            v
      Consumer Group
            |
            v
      Worker Pool
            |
            v
     Business Logic
            |
            v
      Database / APIs
```

This separation provides several advantages:

- Producers and consumers can scale independently.
- Temporary downstream failures do not necessarily block producers.
- Traffic spikes can be absorbed by the broker.
- Multiple consumers can react to the same business event.
- Long-running operations can happen outside the request lifecycle.

However, asynchronous processing changes the failure model.

A successful publish does not mean successful processing. A consumer may crash after performing a business operation but before acknowledging the message. The broker may then deliver that message again.

The architecture must account for these possibilities.

## 2. Design Consumers Around Bounded Concurrency

A common mistake is starting a new goroutine for every incoming message.

```go
func consume(messages <-chan Message) {
    for msg := range messages {
        go process(msg)
    }
}
```

This looks simple, but it provides no control over concurrency.

If messages arrive faster than they can be processed, goroutines accumulate. Each may retain memory, hold resources, or wait on downstream dependencies.

A bounded worker pool provides more predictable resource consumption.

```go
func consume(
    ctx context.Context,
    messages <-chan Message,
    workerCount int,
) {
    var wg sync.WaitGroup

    for i := 0; i < workerCount; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()

            for {
                select {
                case <-ctx.Done():
                    return

                case msg, ok := <-messages:
                    if !ok {
                        return
                    }

                    if err := process(ctx, msg); err != nil {
                        log.Printf("processing failed: %v", err)
                    }
                }
            }
        }()
    }

    wg.Wait()
}
```

This implementation limits the number of concurrently executing workers.

In a real broker integration, the consumer adapter must also manage message acknowledgements, retries, and shutdown. A processing error must not silently become a successful acknowledgement. Section 5 shows one way to turn each processing outcome into an explicit acknowledgement decision.

The important design principle is to make concurrency an explicit capacity decision.

Worker count should be based on the workload:

- CPU-bound processing is constrained by available CPU capacity.
- I/O-bound processing may benefit from higher concurrency.
- Database-backed processing must respect connection-pool capacity.
- External API calls must respect downstream rate limits.

More workers do not automatically mean more throughput.

## 3. Understand Delivery Semantics

One of the most important decisions in event-driven systems is the delivery guarantee.

Common delivery models include:

**At-most-once:** A message is delivered zero or one times. Messages may be lost, but duplicates are avoided.

**At-least-once:** A message is retried until acknowledged according to the broker's delivery rules. Duplicates are possible.

**Exactly-once:** The system provides a defined exactly-once processing outcome within a particular transactional or processing boundary. This is not a universal guarantee that arbitrary external side effects happen exactly once.

For many business systems, at-least-once delivery combined with idempotent processing is a practical approach.

Consider a payment event:

```json
{
  "event_id": "evt-12345",
  "type": "payment.requested",
  "payment_id": "pay-98765",
  "amount": 12500,
  "currency": "CAD"
}
```

If the consumer processes the payment but crashes before acknowledging the event, the broker may redeliver it.

Without duplicate protection, the same business operation could execute twice.

This is where idempotency becomes essential.

## 4. Make Message Processing Idempotent

An operation is idempotent when repeating it produces the same intended outcome as performing it once.

A common implementation uses a unique event identifier and a database constraint.

For example:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

The consumer records the event as processed within the same database transaction as the business operation.

```go
func processPayment(
    ctx context.Context,
    db *sql.DB,
    event PaymentEvent,
) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback()

    result, err := tx.ExecContext(
        ctx,
        `INSERT INTO processed_events (event_id, processed_at)
         VALUES ($1, CURRENT_TIMESTAMP)
         ON CONFLICT (event_id) DO NOTHING`,
        event.ID,
    )
    if err != nil {
        return err
    }

    rows, err := result.RowsAffected()
    if err != nil {
        return err
    }

    if rows == 0 {
        return tx.Commit()
    }

    if err := applyPayment(ctx, tx, event); err != nil {
        return err
    }

    return tx.Commit()
}
```

This example uses PostgreSQL syntax. MySQL, for example, uses `?` placeholders and `INSERT IGNORE` or `ON DUPLICATE KEY UPDATE` instead of `ON CONFLICT`. The pattern is the same: let a unique constraint detect the duplicate.

The important part is that the idempotency record and business state change happen in the same transaction.

If processing fails, both changes roll back. If the event is redelivered after a successful commit, the unique event identifier prevents the business operation from being applied again.

There is an important boundary here: this approach protects transactional database operations. It does not automatically make external API calls, emails, or other side effects exactly once.

For external side effects, use downstream idempotency keys, durable operation state, or an outbox-based workflow.

## 5. Handle Retries Without Creating Retry Storms

Failures are inevitable in distributed systems.

A downstream service may become unavailable, a database connection may time out, or a consumer may encounter a temporary network error.

Retrying can help, but uncontrolled retries can make an outage worse.

Imagine a service receiving 1,000 messages per second while a downstream dependency is unavailable. If every failed message is retried immediately, the dependency receives another wave of requests as soon as it recovers.

Use exponential backoff with jitter:

```go
func retryDelay(attempt int) time.Duration {
    base := 200 * time.Millisecond
    maxDelay := 30 * time.Second

    delay := base * time.Duration(1<<min(attempt, 7))

    if delay > maxDelay {
        delay = maxDelay
    }

    jitter := time.Duration(
        rand.Int64N(int64(delay)/2),
    )

    return delay/2 + jitter
}
```

This uses `rand.Int64N` from `math/rand/v2` (Go 1.22) and the built-in `min` (Go 1.21). Capping the exponent keeps the shift from overflowing on high attempt counts. The result falls between half the delay and the full delay: enough spread that consumers recovering at the same time do not retry in lockstep.

This is an illustrative delay calculation. Production retry policies should also define maximum attempts, total retry duration, and cancellation behavior.

Where the retry happens also matters. Sleeping inside a worker keeps that worker slot occupied and can exceed the broker's acknowledgement or visibility timeout, which triggers a redelivery while the original attempt is still waiting. For longer delays, it is usually better to negatively acknowledge the message and let the broker redeliver it later, or to publish it to a dedicated retry topic with a delay.

A resilient retry strategy should include:

- A bounded number of attempts.
- Exponential backoff.
- Randomized jitter.
- Context-aware cancellation.
- Classification of retryable and permanent errors.
- A dead-letter strategy for messages that cannot be processed.

Not every error deserves a retry.

A temporary network timeout may be retryable. Invalid event data or a business validation failure usually is not.

Repeatedly retrying permanent failures wastes capacity and delays healthy messages.

Go's error wrapping makes this classification explicit. Business logic marks errors that will never succeed, and the consumer decides what to do with the message based on that:

```go
type PermanentError struct {
    Err error
}

func (e *PermanentError) Error() string { return e.Err.Error() }
func (e *PermanentError) Unwrap() error { return e.Err }

func handle(ctx context.Context, msg Message) {
    err := process(ctx, msg)

    var permanent *PermanentError

    switch {
    case err == nil:
        msg.Ack()

    case errors.As(err, &permanent):
        deadLetter(ctx, msg, err)
        msg.Ack()

    case msg.Attempt() >= maxAttempts:
        deadLetter(ctx, msg, err)
        msg.Ack()

    default:
        msg.Nack(retryDelay(msg.Attempt()))
    }
}
```

`Message` here stands in for whatever your broker client provides. The important property is that every outcome is decided on purpose: a message is acknowledged only after it succeeded or was safely moved to the dead-letter queue. If `deadLetter` fails, the message should not be acknowledged.

## 6. Use Dead-Letter Queues for Unprocessable Messages

A dead-letter queue (DLQ) stores messages that cannot be successfully processed after the configured retry policy.

It provides a way to isolate problematic messages without blocking the entire consumer pipeline.

A typical flow looks like this:

```text
        Event Broker
             |
             v
          Consumer
             |
             v
       Process Event
             |
       +-----+-----+
       |           |
    Success      Failure
       |           |
       v           v
   Acknowledge   Retry Policy
                    |
              +-----+-----+
              |           |
           Retry       Attempts
                       Exhausted
                          |
                          v
                     Dead-Letter
                        Queue
```

A DLQ is not a substitute for fixing processing failures.

It should support:

- Error classification and diagnostic metadata.
- Alerting when messages enter the queue.
- Investigation and controlled replay.
- Monitoring of message age and volume.
- Safe handling of sensitive information.

Replaying a message should preserve its original event identity so that idempotency protections remain effective.

## 7. Publish Events Reliably with a Transactional Outbox

Most of the reliability discussion so far is about the consumer. The producer has its own failure mode, often called the dual-write problem.

A service that updates its database and then publishes an event performs two separate writes:

```go
if err := tx.Commit(); err != nil {
    return err
}

// If the process crashes here, the state change is committed
// but the event is never published.
return publisher.Publish(ctx, event)
```

Reversing the order does not help. Publishing first means consumers may react to a change that is later rolled back.

The transactional outbox pattern solves this by writing the event to an `outbox` table in the same transaction as the business change:

```sql
CREATE TABLE outbox (
    id           BIGSERIAL PRIMARY KEY,
    event_id     VARCHAR(100) NOT NULL UNIQUE,
    event_type   VARCHAR(100) NOT NULL,
    payload      JSONB NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP
);
```

A separate relay process reads unpublished rows, publishes them to the broker, and marks them as published:

```go
func relayOutbox(ctx context.Context, db *sql.DB, pub Publisher) error {
    rows, err := db.QueryContext(ctx,
        `SELECT id, event_id, event_type, payload
           FROM outbox
          WHERE published_at IS NULL
          ORDER BY id
          LIMIT 100`)
    if err != nil {
        return err
    }

    events, err := scanOutboxEvents(rows)
    if err != nil {
        return err
    }

    for _, e := range events {
        if err := pub.Publish(ctx, e); err != nil {
            return err // retry on the next poll
        }

        if _, err := db.ExecContext(ctx,
            `UPDATE outbox SET published_at = CURRENT_TIMESTAMP WHERE id = $1`,
            e.ID,
        ); err != nil {
            return err
        }
    }

    return nil
}
```

The relay can still crash between publishing and marking a row as published, so the outbox gives at-least-once publishing, not exactly-once. That is why consumer idempotency from Section 4 is still required. The two patterns work together: the outbox guarantees the event is not lost, and idempotent consumers make duplicates harmless.

If more than one relay instance runs, they need coordination, such as `SELECT ... FOR UPDATE SKIP LOCKED` or leader election, so that they do not publish the same rows concurrently. Change-data-capture tools can replace the polling relay by reading the database's transaction log directly.

## 8. Preserve Ordering Where It Matters

A worker pool processes messages concurrently, which means it also processes them out of order.

If `payment.authorized` and `payment.captured` for the same payment land on different workers, the capture may be handled first. Even when the broker delivers messages in order, the worker pool can reorder them.

Most systems do not need global ordering. They need ordering per business entity: per payment, per account, per order.

A common approach in Go is to shard work by key, so that all messages for the same key go to the same worker:

```go
func consumeOrdered(
    ctx context.Context,
    messages <-chan Message,
    workerCount int,
) {
    shards := make([]chan Message, workerCount)

    var wg sync.WaitGroup

    for i := range shards {
        shards[i] = make(chan Message, 64)

        wg.Add(1)
        go func(in <-chan Message) {
            defer wg.Done()
            for msg := range in {
                handle(ctx, msg)
            }
        }(shards[i])
    }

    for msg := range messages {
        h := fnv.New32a()
        h.Write([]byte(msg.Key()))
        shard := h.Sum32() % uint32(workerCount)

        select {
        case shards[shard] <- msg:
        case <-ctx.Done():
        }
    }

    for _, ch := range shards {
        close(ch)
    }

    wg.Wait()
}
```

Messages for one key are processed sequentially, while different keys still proceed in parallel. Because the dispatcher is the only sender on each shard channel, it can safely close them once the input is exhausted.

This has trade-offs:

- A slow or "hot" key delays every other key on the same shard.
- Retrying a message in place blocks later messages for that key, which is usually what ordering requires, but it reduces throughput.
- Sending a message to a DLQ and moving on breaks ordering for that key. Later events may need to be parked until the failed one is resolved.

Brokers offer the same idea at a larger scale. Kafka orders messages within a partition, and producers choose the partition by key. Ordering inside a consumer process only holds if it is preserved across both layers.

## 9. Apply Backpressure Across the Entire Pipeline

Backpressure is the mechanism that prevents a system from accepting more work than it can process.

A bounded Go channel is one simple example:

```go
jobs := make(chan Message, 500)
```

When the buffer fills, producers must wait or reject additional work.

However, backpressure should not stop at the application boundary.

Consider a consumer processing events from a broker:

- The broker delivers messages faster than workers can process them.
- Workers submit database operations.
- The database connection pool becomes saturated.
- Processing latency increases.
- Unacknowledged messages accumulate.

The system needs to control how much work it pulls from the broker, how many workers it runs, and how much downstream capacity it consumes.

Useful controls include:

- Bounded worker pools.
- Broker-side consumer limits or prefetch settings.
- Database connection-pool limits.
- Rate limiting for external dependencies.
- Queue-depth monitoring.
- Admission control when capacity is exhausted.

A healthy system does not simply maximize the number of messages in flight. It maintains a manageable amount of work while protecting downstream services.

## 10. Implement Graceful Consumer Shutdown

Production consumers must handle deployments, restarts, and infrastructure interruptions.

A process should stop accepting new work, allow in-flight operations to finish within a defined period, and then terminate.

Two contexts are useful here. One signals that shutdown has started. The other controls in-flight processing, so that a shutdown signal does not immediately cancel work that could finish safely:

```go
type Subscription interface {
    Messages() <-chan Message
    // Stop halts delivery. The adapter closes Messages()
    // after its internal sender has exited.
    Stop()
}

func runConsumer(
    ctx context.Context,
    sub Subscription,
    workerCount int,
    shutdownTimeout time.Duration,
) error {
    // Detached from ctx so that in-flight work is not cancelled
    // as soon as shutdown begins.
    procCtx, cancelProc := context.WithCancel(context.WithoutCancel(ctx))
    defer cancelProc()

    var wg sync.WaitGroup

    for i := 0; i < workerCount; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()

            for msg := range sub.Messages() {
                handle(procCtx, msg)
            }
        }()
    }

    <-ctx.Done()

    // Stop receiving new messages. Workers exit once the
    // channel is drained and closed.
    sub.Stop()

    done := make(chan struct{})
    go func() {
        wg.Wait()
        close(done)
    }()

    select {
    case <-done:
        return nil

    case <-time.After(shutdownTimeout):
        // Cancel remaining work. Messages that were not acknowledged
        // will be redelivered to another consumer.
        cancelProc()
        return errors.New("consumer shutdown deadline exceeded")
    }
}
```

`context.WithoutCancel` (Go 1.21) keeps the values of the parent context, such as trace information, but not its cancellation. In-flight work gets the full shutdown window, and `cancelProc` enforces the deadline.

This is still a lifecycle illustration rather than a complete broker integration. The adapter must close its message channel only after its own sender has stopped, and acknowledge or negatively acknowledge messages according to the broker's semantics. Processing code must also respect `procCtx` for the deadline to take effect.

A production shutdown process should:

1. Stop accepting new messages.
2. Stop or pause broker delivery.
3. Allow in-flight processing to finish.
4. Enforce a shutdown deadline.
5. Leave unfinished messages unacknowledged or safely requeue them.
6. Close broker and database connections.

The shutdown deadline matters. A graceful shutdown should not become an indefinite wait.

## 11. Observe the System, Not Just the Consumer

A consumer reporting that it is running does not tell us whether it is healthy.

A useful observability strategy combines metrics, logs, and distributed traces.

Important metrics include:

| Metric | Why it matters |
|---|---|
| Messages consumed | Processing throughput |
| Consumer lag | Distance between produced and consumed work |
| Processing latency | Time spent handling each event |
| Retry count | Frequency of transient or persistent failures |
| DLQ message count | Unprocessable events |
| In-flight messages | Work currently being processed |
| Worker utilization | Whether configured concurrency is being used |
| Downstream latency | Time spent waiting on dependencies |

Structured logs should include identifiers such as:

- Event ID.
- Correlation ID.
- Event type.
- Consumer name.
- Retry attempt.
- Processing outcome.

Distributed tracing should propagate trace context from the producer through the broker to the consumer wherever supported.

This makes it possible to follow an event across service boundaries rather than investigating each component in isolation.

## 12. Architectural Trade-offs Matter More Than the Broker

Choosing Kafka, RabbitMQ, or another messaging platform is only one part of the design.

The more important questions are:

- What delivery semantics does the business require?
- Can consumers safely process duplicate events?
- Does event ordering matter, and within what scope?
- How much processing delay is acceptable?
- What happens when a downstream dependency is unavailable?
- How are failed messages investigated and replayed?
- Can consumers scale without overwhelming shared resources?

These decisions shape the architecture more than the messaging technology itself.

For example, a payment lifecycle may require ordering for events belonging to the same payment, while allowing unrelated payments to be processed concurrently.

That leads to partitioning or routing strategies based on a business key, as shown in Section 8, rather than relying on global ordering across the entire system.

Similarly, a notification system may tolerate duplicate delivery, while a financial state transition requires strong idempotency guarantees.

The architecture should reflect the business semantics, not assume that the broker solves them.

## Conclusion

Building resilient event-driven systems is not simply about moving work into goroutines or introducing a message broker.

It requires understanding how concurrency, delivery guarantees, retries, idempotency, backpressure, and failure recovery interact.

Go provides excellent building blocks for implementing these systems: goroutines, channels, contexts, synchronization primitives, and a strong standard library.

But reliability comes from how these primitives are composed and how the system behaves when individual components fail.

A useful way to think about event-driven reliability is:

**Bound the work. Expect duplicates. Retry deliberately. Preserve business invariants. Observe everything.**

These principles apply regardless of the messaging platform or programming language.

---

## Closing the Series

Across this eight-part series, we explored concurrency in Go beyond goroutines and channels, the runtime scheduler, worker pools, the memory model, rate limiting, goroutine lifecycle management, performance optimization, and resilient event-driven architectures.

This final part reused ideas from almost every earlier one: bounded worker pools from Part 3, cancellation and goroutine ownership from Part 6, rate limiting from Part 5, and measuring before optimizing from Part 7.

The common theme is that concurrency is not just a language feature. It is a systems-design decision.

Writing concurrent code is relatively easy. Building systems that remain predictable, efficient, and reliable under production load requires a deeper understanding of resource management, synchronization, failure modes, and trade-offs.

That is the engineering behind systems that scale.

---

*Further reading:*

- [Go context Package](https://pkg.go.dev/context)
- [Go Blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors)
- [math/rand/v2](https://pkg.go.dev/math/rand/v2)
- [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Apache Kafka Documentation: Message Delivery Semantics](https://kafka.apache.org/documentation/#semantics)
