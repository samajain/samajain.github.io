---
title: "Designing Reliable Webhooks"
date: 2025-04-17T20:30:00-04:00
slug: designing-reliable-webhooks
excerpt: "Webhooks from the sender's side: at-least-once delivery from an outbox, retry schedules that span days, short timeouts, HMAC signatures with replay protection and secret rotation, why ordering can't be promised, thin vs fat events, isolating slow endpoints, and blocking SSRF. With Go code for signing and verification."
categories:
  - backend
tags:
  - api-design
  - webhooks
  - payments
  - reliability
  - go
series: backend-engineering-essentials
series_part: 9
---

{% include series.html %}

A payment succeeds. The merchant's checkout page showed the customer a spinner, then a confirmation. But the merchant's fulfilment system ships orders when it receives a `charge.succeeded` webhook, and that webhook never arrived. Their endpoint was returning errors for twenty minutes during a deploy, and the sender gave up after three quick retries.

The customer paid. The order never shipped.

Webhooks look simple: when something happens, send an HTTP `POST` to a URL the customer configured. In practice they're a distributed systems problem in disguise. You're delivering messages to thousands of endpoints you don't control, running on infrastructure of wildly varying quality, over the public internet, and every one of those messages may represent money.

In this post we'll design a webhook system from the sender's side: delivery guarantees, retries, security, ordering, isolation and the guidance you give to receivers.

## 1. Delivery Guarantees

A webhook system can realistically offer **at-least-once delivery**: every event will be delivered, possibly more than once.

- **At-most-once** (fire and forget) loses events whenever an endpoint is down, which is unacceptable for payment events.
- **Exactly-once** is impossible to guarantee across an HTTP call to a system you don't control. If the merchant's server processes the event and the connection drops before your sender sees the `200`, you can't know it succeeded, so you must retry.

So the contract is: **we will keep trying until you acknowledge, and you must handle duplicates.** Every event carries a unique ID so receivers can deduplicate.

## 2. Don't Lose the Event in the First Place

At-least-once starts before the first delivery attempt. The event must be recorded durably **in the same transaction** as the state change that caused it.

If the payments service commits a charge and then publishes an event in a separate step, a crash in between means the charge exists and the event doesn't. No amount of retrying fixes an event that was never created.

This is the transactional outbox pattern from the [event-driven systems post](/2024/resilient-event-driven-systems-with-go/):

```sql
BEGIN;
UPDATE charges SET status = 'succeeded' WHERE id = 'ch_3NzK8q';
INSERT INTO outbox (event_id, type, payload)
VALUES ('evt_1Q2w3E', 'charge.succeeded', '{...}');
COMMIT;
```

A relay reads the outbox and hands events to the webhook system, which fans each event out to every endpoint subscribed to that event type.

## 3. Architecture

```text
 [Payments DB + outbox]
          |
          v
   [Event stream]  ──► other internal consumers
          |
          v
   [Fan-out: which endpoints want this event?]
          |
          v
   [Delivery queue, one message per (event, endpoint)]
          |
          v
   [Delivery workers] ──► egress proxy ──► merchant endpoints
          |
          v
   [Delivery log: attempts, status codes, latency]
```

Two design choices matter most:

- **One delivery task per event per endpoint.** If a merchant has three endpoints subscribed, that's three independent deliveries, each with its own retry state. One failing endpoint doesn't affect the others.
- **A queue, not a log, for deliveries.** As we discussed in the [queues vs streams post](/2024/message-queues-vs-event-streams/), webhook deliveries are independent tasks that need per-message retries, delays and dead-lettering. A slow merchant must never block a partition shared with other merchants.

## 4. Sending a Webhook

Each delivery attempt:

```go
type Delivery struct {
    EventID    string
    EndpointID string
    URL        string
    Payload    []byte
    Attempt    int
}

var webhookClient = &http.Client{
    Timeout: 10 * time.Second,
    // Don't follow redirects: a redirect could point at an internal address,
    // and the configured URL is what the merchant registered.
    CheckRedirect: func(*http.Request, []*http.Request) error {
        return http.ErrUseLastResponse
    },
}

type Outcome int

const (
    Delivered Outcome = iota
    RetryLater
    GiveUp
)

func deliver(ctx context.Context, d Delivery, secret []byte) Outcome {
    ts := time.Now().Unix()

    req, err := http.NewRequestWithContext(ctx, http.MethodPost, d.URL, bytes.NewReader(d.Payload))
    if err != nil {
        return GiveUp // malformed URL; needs merchant action
    }
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Webhook-Id", d.EventID)
    req.Header.Set("Webhook-Signature", sign(secret, ts, d.Payload))

    resp, err := webhookClient.Do(req)
    if err != nil {
        return RetryLater // timeout, connection refused, TLS error...
    }
    defer resp.Body.Close()
    io.Copy(io.Discard, io.LimitReader(resp.Body, 64<<10))

    switch {
    case resp.StatusCode >= 200 && resp.StatusCode < 300:
        return Delivered
    default:
        // 4xx and 5xx are both retried: a 404 or 401 during a merchant's
        // deploy is common and usually temporary.
        return RetryLater
    }
}
```

A few deliberate choices:

- **Any 2xx is success.** Anything else, including 3xx, is a failure.
- **Short timeout.** Ten seconds is generous. Receivers should acknowledge quickly and process asynchronously (more on that below). Long timeouts tie up your workers on slow endpoints.
- **Retry 4xx as well as 5xx.** For normal APIs, a 4xx means "don't retry." For webhooks, a `404` or `401` often means the merchant's deploy is half done or their auth middleware is misconfigured for a few minutes. Retrying is usually right; giving up immediately loses events.
- **Read and discard a bounded amount of the response,** so connections can be reused, without letting a misbehaving endpoint stream gigabytes back at you.

## 5. Retry Schedules That Span Days

Merchant outages aren't measured in seconds. A broken deploy can take hours to fix; a weekend outage can last days. Retries need to cover that.

A typical schedule uses exponential backoff with jitter, capped, over several days:

```text
Attempt 1:  immediately
Attempt 2:  ~1 minute
Attempt 3:  ~5 minutes
Attempt 4:  ~30 minutes
Attempt 5:  ~2 hours
Attempt 6:  ~5 hours
Attempt 7+: every ~10 hours, up to ~3 days total
```

After the final attempt, the delivery is marked failed and kept, so the merchant can see it and replay it later.

Retry scheduling needs a delay mechanism: a queue with delayed delivery (like SQS delay or visibility timeouts), a database table of scheduled deliveries polled by workers, or a dedicated scheduler. Long delays (hours) are better stored durably than held in memory.

## 6. Isolating Endpoints From Each Other

At scale, some fraction of endpoints is always broken. Some time out on every request. A naive system ends up spending most of its capacity waiting on endpoints that will never respond.

Protections:

- **Per-endpoint concurrency limits.** No single endpoint can occupy more than a few workers at once.
- **Per-endpoint circuit breaking.** After repeated failures, stop attempting deliveries to that endpoint for a while and schedule its pending deliveries for later, instead of trying each one and waiting for each timeout.
- **Separate pools for healthy and unhealthy endpoints.** Endpoints with a history of failures are moved to a lower-priority pool, so healthy merchants get low-latency delivery.
- **Automatic disabling with notification.** If an endpoint has failed continuously for days, disable it and email the merchant. Keep the events so they can replay them after fixing the problem.

The goal is that one merchant's broken endpoint costs them delayed webhooks, and costs everyone else nothing.

## 7. Signing Webhooks

Receivers need to know a webhook really came from you, not from an attacker who discovered their endpoint URL. The standard approach is an **HMAC signature** with a per-endpoint secret.

Sign the timestamp together with the raw body, so a captured webhook can't be replayed later:

```go
func sign(secret []byte, ts int64, payload []byte) string {
    mac := hmac.New(sha256.New, secret)
    fmt.Fprintf(mac, "%d.", ts)
    mac.Write(payload)
    return fmt.Sprintf("t=%d,v1=%s", ts, hex.EncodeToString(mac.Sum(nil)))
}
```

On the receiving side, verification:

```go
const tolerance = 5 * time.Minute

var ErrBadSignature = errors.New("invalid webhook signature")

func Verify(header string, payload []byte, secrets [][]byte, now time.Time) error {
    var ts int64
    var sigs [][]byte

    for _, part := range strings.Split(header, ",") {
        k, v, ok := strings.Cut(part, "=")
        if !ok {
            continue
        }
        switch k {
        case "t":
            ts, _ = strconv.ParseInt(v, 10, 64)
        case "v1":
            if b, err := hex.DecodeString(v); err == nil {
                sigs = append(sigs, b)
            }
        }
    }

    if ts == 0 || len(sigs) == 0 {
        return ErrBadSignature
    }

    // Reject old (or far-future) timestamps to limit replay attacks.
    if d := now.Sub(time.Unix(ts, 0)); d > tolerance || d < -tolerance {
        return ErrBadSignature
    }

    for _, secret := range secrets {
        mac := hmac.New(sha256.New, secret)
        fmt.Fprintf(mac, "%d.", ts)
        mac.Write(payload)
        expected := mac.Sum(nil)

        for _, sig := range sigs {
            if hmac.Equal(expected, sig) { // constant-time comparison
                return nil
            }
        }
    }
    return ErrBadSignature
}
```

Details that matter:

- **Sign the raw bytes.** Receivers must verify against the exact body received, before parsing. Re-serializing JSON changes whitespace and field order and breaks the signature. This is the most common integration bug.
- **Constant-time comparison** (`hmac.Equal`) prevents timing attacks.
- **Timestamp tolerance** limits replay. Combined with event-ID deduplication, replays become harmless.
- **Support multiple signatures and secrets** for rotation. When a merchant rotates their secret, send signatures with both the old and new secret for a period, so they can deploy the new secret without dropping events.

The header format above follows a widely used convention; the Standard Webhooks specification defines a similar scheme that's worth looking at if you're designing a new system.

## 8. Ordering

Webhooks will arrive out of order. There's no practical way to prevent it:

- Retries mean an earlier event can be delivered after a later one.
- Parallel delivery workers can finish in any order.
- The merchant's load balancer may route concurrent requests to different servers.

So don't promise ordering. Instead, give receivers what they need to cope:

- **A `created` timestamp and the object's current state** in each event, so receivers can ignore events older than what they've already processed.
- **The ability to fetch the latest state.** Receivers that care about correctness can treat a webhook as a notification ("charge ch_3NzK8q changed") and call `GET /v1/charges/ch_3NzK8q` to read the authoritative current state.

### Thin vs fat events

This leads to a design choice:

- **Fat events** include the full object in the payload. Convenient: receivers often don't need another API call. But the payload is a snapshot at event time, which may be stale by the time it's processed, and it's tied to an API version.
- **Thin events** include only the event type and object ID. Receivers always fetch the current state. More API calls, but no stale data and simpler versioning.

Many platforms send fat events by default and recommend fetching current state for anything critical. Either way, document clearly what the payload represents.

## 9. Security: Don't Let Webhooks Reach Your Network

A webhook URL is supplied by your customer, and your servers make requests to it. That's a textbook setup for **server-side request forgery (SSRF)**: a merchant (or attacker) registers `http://169.254.169.254/latest/meta-data/` or `http://10.0.3.7:8080/admin`, and your webhook workers dutifully call internal services or cloud metadata endpoints.

Defences:

- **Send all webhook traffic through an egress proxy** that only allows public internet destinations, as described in the [API gateways post](/2024/api-gateways-proxies-and-service-discovery/).
- **Resolve and validate the IP** at connection time, not only at registration time, and reject private, loopback, link-local and metadata ranges. Validate after DNS resolution, because a hostname can resolve to an internal address, or change between checks (DNS rebinding).
- **Don't follow redirects,** or re-validate every hop if you must.
- **Require HTTPS** for production endpoints.
- **Run delivery workers in an isolated network segment** with no access to internal services.

## 10. Guidance for Receivers

A webhook system is only as reliable as its receivers. Document this, and build it into SDKs and examples:

1. **Verify the signature** using the raw body, before doing anything else.
2. **Respond with 2xx quickly.** Put the event on your own queue and process it asynchronously. Don't do slow work, like calling other APIs or sending emails, before responding.
3. **Deduplicate by event ID.** Store processed IDs with a unique constraint; skip duplicates.
4. **Don't depend on order.** Use timestamps or fetch the current object state.
5. **Handle unknown event types** gracefully. New types will be added.
6. **Don't rely on webhooks alone** for critical flows. Periodically reconcile against the API (for example, list recent charges) to catch anything missed.

The last point is important for both sides. Webhooks are a fast path for updates, not the system of record. The API is the source of truth.

## 11. Observability for Merchants

When a merchant says "we never got the webhook," you need to answer quickly. Expose:

- **A delivery log per endpoint:** every attempt, timestamp, response status, latency and a truncated response body.
- **Manual replay** of individual events or a time range.
- **Endpoint health:** recent success rate, current retry backlog, whether it's disabled.
- **Test events** that merchants can trigger to check their integration.

Internally, track delivery latency (event created to first successful delivery), success rate per attempt, retry backlog size and the number of disabled endpoints. A growing backlog across many endpoints usually means a problem on your side, not theirs.

## Conclusion

Reliable webhooks require treating each delivery as a distributed systems problem:

- **At-least-once delivery,** with unique event IDs for deduplication.
- **Durable events from the start** via a transactional outbox.
- **Independent delivery tasks** per event and endpoint, in a queue rather than a shared log.
- **Retries spanning days,** with backoff, jitter and a manual replay path.
- **Isolation** so broken endpoints only hurt themselves.
- **HMAC signatures** over timestamp and raw body, with replay protection and secret rotation.
- **No ordering promises;** give receivers timestamps and an API to fetch current state.
- **SSRF protection** through egress controls and IP validation.
- **Clear receiver guidance:** verify, acknowledge fast, deduplicate, reconcile.

When the event is "the customer paid," every one of these details is the difference between an order that ships and one that doesn't.

### What's next?

In Part 10, the final part of this series, we'll look at the work that happens after the request has returned:

**Background Jobs Done Right**

We'll cover job queues, scheduling, visibility timeouts, retries, poison jobs and how to design jobs that are safe to run twice, or not finish at all.

---

*Further reading:*

- [Standard Webhooks Specification](https://www.standardwebhooks.com/)
- [Stripe Documentation: Receive Stripe Events in Your Webhook Endpoint](https://docs.stripe.com/webhooks)
- [OWASP: Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Go crypto/hmac: Equal](https://pkg.go.dev/crypto/hmac#Equal)
