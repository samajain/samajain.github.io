---
title: "Timeouts and Retries: The Fundamentals"
date: 2024-08-23T07:40:00-04:00
slug: timeouts-and-retries-fundamentals
excerpt: "Why every network call needs a timeout, how to pick one from data instead of guessing, why a timeout is an unknown outcome rather than a failure, and how to retry without amplifying an outage or charging a customer twice."
categories:
  - system-design
tags:
  - system-design
  - reliability
  - retries
  - payments
  - go
series: system-design-fundamentals
series_part: 6
---

{% include series.html %}

Every distributed system eventually meets the same situation: you sent a request, and nothing came back.

Maybe the server is slow. Maybe it crashed. Maybe it processed the request perfectly and the response got lost on the way back. From the caller's side, these all look identical: silence.

What you do next, how long you wait and whether you try again, is one of the most consequential decisions in backend engineering. Get it wrong one way and a slow dependency ties up every thread you have. Get it wrong the other way and a brief blip turns into a retry storm, or a customer gets charged twice.

This post covers the fundamentals of timeouts and retries. Later in this blog we'll go deeper into deadline propagation, retry budgets and circuit breakers. Here we focus on the core ideas that every backend service needs to get right.

## 1. Every Network Call Needs a Timeout

A call without a timeout can wait forever. In practice "forever" means until something else gives up: the client, the load balancer, or the TCP stack, which can take many minutes.

While it waits, the caller holds resources: a goroutine, a database connection, a slot in a worker pool, memory for the request. In Part 3 we saw Little's Law: concurrency equals arrival rate times time in system. If a dependency stops responding and calls never time out, time in system grows without limit, and so does concurrency, until something runs out.

That is how a slow dependency becomes your outage.

Go makes this easy to get wrong. The default HTTP client has **no timeout at all**:

```go
// Waits indefinitely if the server accepts the connection but never responds.
resp, err := http.Get("https://network.example.com/authorize")
```

A safer client sets timeouts at several levels:

```go
var networkClient = &http.Client{
    // Upper bound on the whole exchange, including reading the body.
    Timeout: 2 * time.Second,
    Transport: &http.Transport{
        DialContext: (&net.Dialer{
            Timeout:   500 * time.Millisecond, // TCP connect
            KeepAlive: 30 * time.Second,
        }).DialContext,
        TLSHandshakeTimeout:   500 * time.Millisecond,
        ResponseHeaderTimeout: 1500 * time.Millisecond,
        IdleConnTimeout:       90 * time.Second,
        MaxIdleConnsPerHost:   100,
    },
}
```

Each timeout protects against a different failure:

| Timeout | Protects against |
|---|---|
| Connect | Host unreachable, packets silently dropped |
| TLS handshake | Overloaded or misbehaving TLS endpoint |
| Response header | Server accepted the request but is stuck processing |
| Overall | Slow body transfer, or everything above adding up |

Per-request deadlines are better expressed with a context, so the same deadline flows into database queries and downstream calls:

```go
ctx, cancel := context.WithTimeout(ctx, 1200*time.Millisecond)
defer cancel()

req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, body)
```

Database drivers, gRPC clients and message brokers all have their own timeout settings. Each deserves the same attention. A default of "no timeout" or "30 seconds" is almost never right for a service on a latency-sensitive path.

## 2. Choosing a Timeout Value

A timeout that is too long doesn't protect you. A timeout that is too short fails requests that would have succeeded.

The best starting point is data. Look at the dependency's latency distribution under normal conditions:

```text
Card network authorization latency (last 7 days):
  p50:   180 ms
  p99:   650 ms
  p99.9: 1,100 ms
  max:   9,800 ms
```

A timeout somewhere above p99.9, say 1.5 seconds, lets nearly all healthy requests complete while cutting off the pathological ones. Setting it at 10 seconds would protect against nothing; setting it at 300 ms would fail a third of normal requests.

Then check it against your **latency budget**. If your own API promises merchants a response within 2 seconds, a 1.5-second network timeout leaves 500 ms for everything else. If you also retry once after a timeout, the worst case becomes 3 seconds, which breaks the promise. Timeouts and retries have to be designed together.

Finally, timeouts should get **shorter** as you go deeper into the call chain. If your API has 2 seconds and calls a service that calls a database, the service should get less than 2 seconds and the database less than that. A downstream call that outlives its caller's deadline is wasted work: nobody is waiting for its answer.

## 3. A Timeout Is Not a Failure

This is the most important idea in this post.

When a call fails with a clear error, say a `400 Bad Request` or "card declined," you know what happened. When a call times out, you don't. There are three possible outcomes, not two:

```text
Success  - the operation happened, and you know it
Failure  - the operation did not happen, and you know it
Unknown  - the operation may or may not have happened
```

A timeout is always **unknown**. The request may never have arrived. It may have arrived and failed. Or it may have succeeded, with only the response lost.

For a read, this barely matters. Retry it.

For a payment, it matters enormously:

- If you treat the timeout as a failure and tell the merchant the charge failed, but the network actually approved it, the customer has been charged for an order the merchant thinks wasn't paid.
- If you treat the timeout as a failure and retry blindly, the network may now approve the charge twice.

The correct approach is to model the unknown state explicitly:

1. Mark the charge as `pending` (or `unknown`), not `failed`.
2. Resolve it by **asking** the downstream system what happened, using an identifier you sent with the original request.
3. Only then transition to `succeeded` or `failed`.

```go
func (s *Service) authorize(ctx context.Context, ch *Charge) error {
    resp, err := s.network.Authorize(ctx, AuthorizeRequest{
        Reference: ch.ID, // our unique ID, so we can look the outcome up later
        Amount:    ch.Amount,
        Currency:  ch.Currency,
        Source:    ch.Source,
    })

    switch {
    case err == nil:
        return s.store.Complete(ctx, ch.ID, resp.Approved, resp.NetworkRef)

    case isDefinitiveFailure(err):
        // e.g. validation error: the network rejected the request outright.
        return s.store.Fail(ctx, ch.ID, err)

    default:
        // Timeout, connection reset, 5xx: we don't know what happened.
        // Leave the charge pending; a reconciler will query the network
        // by reference and settle the final state.
        return s.store.MarkUnknown(ctx, ch.ID, err)
    }
}
```

The reconciler is a background process that finds charges stuck in the unknown state and queries the network for each one. This pattern shows up everywhere money moves: bank transfers, card payments, brokerage order routing. Systems that skip it end up reconciling by hand, from spreadsheets, after customers complain.

## 4. What to Retry

Retries are useful because many failures are transient: a dropped packet, a server restarting during a deploy, a brief overload. A second attempt a moment later often succeeds.

But not every failure is worth retrying, and not every request is safe to retry.

**Retry only transient failures:**

| Retry | Don't retry |
|---|---|
| Connection refused / reset | 400 Bad Request, validation errors |
| Timeouts (if the operation is safe to repeat) | 401 / 403 authentication and permission errors |
| 502, 503, 504 | 404 Not Found (usually) |
| 429 Too Many Requests (after the indicated delay) | 409 Conflict / business rule violations |
| gRPC `UNAVAILABLE` | Card declined, insufficient funds |

Retrying a permanent error just wastes capacity and delays the inevitable.

**Retry only operations that are safe to repeat.** An operation is safe to retry if it is **idempotent**: doing it twice has the same effect as doing it once.

- Reads are naturally idempotent.
- `PUT` and `DELETE` are idempotent by design, if implemented correctly.
- `POST /charges` is not idempotent, unless the API supports idempotency keys.

Idempotency keys turn an unsafe operation into a safe one. The client generates a unique key per logical operation and sends it with every attempt. The server stores the result of the first attempt under that key and returns the same result for any repeat.

The critical detail is that **the key is generated once per operation, not once per attempt**:

```go
func (c *Client) CreateCharge(ctx context.Context, req ChargeRequest) (*Charge, error) {
    key := uuid.NewString() // once, outside the retry loop

    return retry(ctx, 3, func(ctx context.Context) (*Charge, error) {
        return c.post(ctx, "/v1/charges", req, key)
    })
}
```

Generating a new key inside the loop defeats the purpose: each retry would look like a brand-new charge.

## 5. How to Retry: Backoff and Jitter

Retrying immediately is usually wrong. If a server is overloaded, an immediate retry adds load at the worst possible moment.

**Exponential backoff** waits longer after each failed attempt: 100 ms, 200 ms, 400 ms, 800 ms. It gives the dependency time to recover.

**Jitter** randomizes the wait. Without it, clients that failed at the same moment all retry at the same moment, in synchronized waves. With jitter, retries spread out over time.

A common and effective approach is "full jitter": wait a random duration between zero and the exponential backoff value.

```go
func retry[T any](
    ctx context.Context,
    maxAttempts int,
    op func(context.Context) (T, error),
) (T, error) {
    const (
        base     = 100 * time.Millisecond
        maxDelay = 5 * time.Second
    )

    var zero T
    var lastErr error

    for attempt := 0; attempt < maxAttempts; attempt++ {
        result, err := op(ctx)
        if err == nil {
            return result, nil
        }
        if !isRetryable(err) {
            return zero, err
        }
        lastErr = err

        if attempt == maxAttempts-1 {
            break
        }

        backoff := min(base<<attempt, maxDelay)
        delay := time.Duration(rand.Int64N(int64(backoff)))

        select {
        case <-time.After(delay):
        case <-ctx.Done():
            return zero, ctx.Err()
        }
    }

    return zero, fmt.Errorf("after %d attempts: %w", maxAttempts, lastErr)
}
```

Three properties matter here:

- **Bounded attempts.** Retries end. Three attempts is a common default for synchronous calls.
- **Context-aware waiting.** If the caller's deadline expires, stop retrying immediately.
- **Error classification.** `isRetryable` decides which errors deserve another attempt.

If the server sends a `Retry-After` header with a `429` or `503`, respect it. The server knows its own state better than your backoff formula does.

## 6. Retries Multiply

Retries at one layer are reasonable. Retries at every layer are dangerous.

Consider a request path with three layers, each retrying up to three times:

```text
Client  →  API Gateway  →  Payments Service  →  Database
  3x          3x                3x
```

If the database is down, a single client request can produce up to `3 × 3 × 3 = 27` database attempts. During an outage, every client request becomes 27 requests, all aimed at the component that is already failing. Retries meant to improve reliability now prevent recovery.

The same happens across many clients. In the [event-driven systems post](/2024/resilient-event-driven-systems-with-go/), we saw how a backlog of failed messages retried at once can overwhelm a dependency the moment it comes back.

Ways to contain it:

- **Retry at one layer.** Usually the layer closest to the user, or the one with the most context about whether retrying is safe. Inner layers fail fast.
- **Use a retry budget.** Allow retries only while they stay below a fraction of normal traffic, for example 10%. When the budget is exhausted, failures are returned immediately. This keeps retries helpful for occasional errors and harmless during widespread ones.
- **Respect the deadline.** If the original request has 200 ms left, don't start a retry that needs 500 ms.
- **Stop when it's clearly down.** Circuit breakers, which we'll cover in a later post, stop calling a dependency that is failing consistently.

## 7. Putting It Together

For any network call on a critical path, you should be able to answer:

1. **What is the timeout?** Chosen from the dependency's latency distribution and your own latency budget.
2. **What happens on timeout?** Is the outcome unknown? If so, how is it resolved?
3. **Is the operation safe to retry?** Naturally idempotent, or protected by an idempotency key generated once per operation?
4. **Which errors are retried?** Transient ones only.
5. **How are retries spaced?** Exponential backoff with jitter, respecting `Retry-After`.
6. **How are retries bounded?** Attempt limits, deadlines, retry budgets, and a single retrying layer.

If you can't answer these for a call, that call is a latent incident.

## Conclusion

Timeouts and retries look like small configuration details. They are actually some of the most important design decisions in a distributed system:

- Without timeouts, slow dependencies exhaust your resources.
- Without understanding that timeouts are **unknown outcomes**, you either lose track of money or move it twice.
- Without idempotency, retries are unsafe.
- Without backoff, jitter and budgets, retries amplify the outages they are meant to survive.

In payment systems these ideas aren't optional. Customers forgive slow. They don't forgive charged twice.

### What's next?

In Part 7, we'll turn to the database, where so many of these requests end up:

**Database Indexing: B-Trees vs LSM-Trees**

We'll look at how the two dominant storage engine designs lay out data on disk, why one favours reads and the other writes, and how to design indexes without killing write throughput.

---

*Further reading:*

- [AWS Builders' Library: Timeouts, Retries and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Stripe Blog: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [The Complete Guide to Go net/http Timeouts (Cloudflare)](https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/)
