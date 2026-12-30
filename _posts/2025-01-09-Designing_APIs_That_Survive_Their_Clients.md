---
title: "Designing APIs That Survive Their Clients"
date: 2025-01-09T20:10:00-05:00
slug: designing-apis-that-survive-their-clients
excerpt: "Public APIs are promises you keep for years. Resource modelling, prefixed IDs, what counts as a breaking change, open enums, a structured error contract, and versioning strategies that let a payments API evolve without breaking the integrations built on it."
categories:
  - backend
tags:
  - api-design
  - backend
  - payments
  - go
series: backend-engineering-essentials
series_part: 1
---

{% include series.html %}

Internal code can be refactored whenever you like. A public API can't.

Once a merchant has integrated with your payments API, their checkout depends on every detail of it: field names, status values, error formats, even behaviour you never documented. They wrote that integration once, maybe years ago, and the engineer who wrote it may have left. If you change something they rely on, their checkout breaks, and they find out from their customers.

That makes API design one of the highest-leverage decisions in backend engineering. A good API is easy to integrate, hard to misuse and able to evolve for years without breaking anyone. A bad one either freezes your system in place or breaks its clients every few months.

This post starts a new series on backend engineering essentials: the practical craft of building services that hold up in production. We start at the boundary, with the API.

## 1. Hyrum's Law: Clients Depend on Everything

> With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviours of your system will be depended on by somebody.

This observation, known as Hyrum's Law, is the most important thing to understand about public APIs.

Clients will depend on:

- The order of fields in a JSON response, if someone parses it with a regex.
- The order of items in a list you never promised to sort.
- The exact wording of error messages, if someone matches on them.
- Timing: a webhook that always arrived before the API response, until one day it didn't.
- The format of IDs, if someone validates them with a pattern.

You can't prevent all of this, but you can design to limit it. Make the contract explicit, make the things clients should depend on easy to use, and make the things they shouldn't depend on clearly unstable.

## 2. Model Resources, Not Procedures

A resource-oriented API is organized around nouns, with a small set of standard operations on each:

```http
POST   /v1/charges                  create a charge
GET    /v1/charges/ch_3NzK8q        retrieve a charge
GET    /v1/charges?customer=cus_9a  list charges
POST   /v1/refunds                  create a refund (for a charge)
```

Compare that with a procedural style:

```http
POST /v1/chargeCard
POST /v1/getChargeStatus
POST /v1/refundChargePartially
```

The resource style scales better as the API grows. Clients learn the pattern once and apply it everywhere. Each new resource fits into a predictable shape.

Some operations don't map naturally to create, read, update and delete. Capturing an authorized charge or cancelling a payout are **state transitions**. A common approach is a sub-resource action:

```http
POST /v1/charges/ch_3NzK8q/capture
POST /v1/payouts/po_1x2y/cancel
```

It's explicit about intent, maps to a single state transition, and avoids clients sending `PATCH {"status": "captured"}`, which would let them attempt arbitrary transitions.

### Model the state machine explicitly

Most financial resources have a lifecycle. Document it as part of the API:

```text
Charge:   pending ──► succeeded ──► (refunded | partially_refunded)
              └─────► failed

Payout:   pending ──► in_transit ──► paid
              └──────────┴─────────► failed / canceled
```

Clients need to know which states are terminal, which transitions are possible, and which events signal each transition. An undocumented state machine gets reverse-engineered from production behaviour, which is Hyrum's Law at work.

## 3. Identifiers

IDs look like a trivial detail. They are one of the most visible parts of an API.

**Use opaque string IDs with type prefixes.**

```text
ch_3NzK8qL2eZvKYlo2
cus_9aB7xY2mQ4
re_1Kp0Zt8vNb
```

- The prefix makes IDs self-describing in logs, support tickets and error messages. An engineer seeing `re_1Kp0Zt8vNb` knows it's a refund.
- It prevents a whole class of bugs where an ID of one type is passed where another is expected. The API can reject `cus_...` in a `charge` field with a clear error.
- Strings let you change the underlying ID scheme later (from sequential numbers to random, or to encode a shard as we saw in the partitioning post) without breaking clients.

**Don't expose sequential integers.** They leak business volume (charge 1,000,233 tells a competitor roughly how many charges you've processed), invite enumeration attacks, and make it hard to shard later.

**Document IDs as opaque.** Say explicitly that clients must not parse them, and that length and format may change. Some clients will parse them anyway, but at least the contract is clear.

## 4. Representing Data

A few conventions avoid entire categories of integration bugs:

- **Money as integers in minor units, with an explicit currency.** `{"amount": 12500, "currency": "cad"}` means $125.00 CAD. Never floats, never formatted strings. (We'll cover money in depth later in this series.)
- **Timestamps in one unambiguous format.** Either Unix seconds or RFC 3339 in UTC (`2025-01-09T20:10:00Z`). Pick one and use it everywhere.
- **Consistent naming.** If it's `created` in one resource, don't make it `createdAt` in another and `creation_time` in a third. Pick snake_case or camelCase once.
- **Nullable vs absent.** Decide whether optional fields are always present with `null`, or omitted. Clients will write code assuming one or the other.
- **Booleans that might become states should start as enums.** `"refunded": true` becomes awkward when partial refunds arrive. `"refund_status": "partial"` scales.

## 5. What Counts as a Breaking Change

You need a precise, shared definition of what's safe to change. A common one:

**Backward-compatible (safe):**

- Adding a new endpoint or resource.
- Adding an optional request parameter.
- Adding a new field to a response.
- Adding a new value to an enum, **if** clients were told to expect this.
- Changing the format of opaque IDs, if documented as opaque.
- Changing error message text (but not error codes).

**Breaking:**

- Removing or renaming a field or endpoint.
- Changing a field's type (`"amount": "125.00"` to `"amount": 12500`).
- Making an optional parameter required.
- Changing the meaning of an existing field or status.
- Changing default behaviour, like what happens when a parameter is omitted.
- Adding new validation that rejects previously accepted requests.

The last two are the ones teams miss most often. Changing a default page size from 100 to 10 doesn't change the schema at all, and still breaks every client that relied on getting 100 results.

### Open enums

Enums are a special trap. Suppose charges can be `succeeded` or `failed`, and you later add `requires_action` for 3-D Secure authentication. A client that wrote:

```go
switch charge.Status {
case "succeeded":
    fulfil(order)
default:
    markFailed(order) // now wrongly fails every requires_action charge
}
```

has a bug the moment the new status ships, even though you only **added** a value.

The defence is to tell clients upfront, in the documentation and SDKs, that enums are open: new values may appear, and unknown values must be handled safely, usually by treating them as "not yet final" and checking again later. Then make adding enum values a deliberate, announced change, and test the major SDKs against it.

## 6. Errors Are Part of the Contract

Clients write code against your errors as much as against your successes. An error response should tell them three things: **what kind of problem it is, whether retrying could help, and what to show or log.**

A structured error format:

```json
{
  "error": {
    "type": "card_error",
    "code": "insufficient_funds",
    "message": "The card has insufficient funds to complete the purchase.",
    "param": "source",
    "request_id": "req_8fK2mQ0zX1"
  }
}
```

- **`type`** groups errors by how clients should react: invalid request (fix your code), authentication (fix your keys), card error (show the customer), rate limit (slow down), API error (our problem; retry safely).
- **`code`** is a stable, machine-readable identifier. Clients branch on this, never on `message`.
- **`message`** is human-readable and can change.
- **`param`** points to the offending field for validation errors.
- **`request_id`** lets support find the exact request in your logs.

Use HTTP status codes consistently alongside it:

| Status | Meaning | Retry? |
|---|---|---|
| 400 | Invalid request | No; fix the request |
| 401 / 403 | Authentication / permission | No |
| 402 | Request valid but payment failed (e.g. declined) | No (not the same request) |
| 404 | Resource not found | No |
| 409 | Conflict (e.g. idempotency key reused with different parameters) | No |
| 429 | Rate limited | Yes, after `Retry-After` |
| 500 / 502 / 503 | Server-side problem | Yes, with the same idempotency key |

In Go, keeping errors structured end to end makes this easy to enforce:

```go
type APIError struct {
    Status  int    `json:"-"`
    Type    string `json:"type"`
    Code    string `json:"code,omitempty"`
    Message string `json:"message"`
    Param   string `json:"param,omitempty"`
}

func (e *APIError) Error() string { return e.Type + ": " + e.Message }

func writeError(w http.ResponseWriter, r *http.Request, err error) {
    var apiErr *APIError
    if !errors.As(err, &apiErr) {
        // Unknown errors never leak internal details to clients.
        apiErr = &APIError{
            Status:  http.StatusInternalServerError,
            Type:    "api_error",
            Message: "An unexpected error occurred.",
        }
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(apiErr.Status)
    json.NewEncoder(w).Encode(map[string]any{
        "error": struct {
            *APIError
            RequestID string `json:"request_id"`
        }{apiErr, requestID(r.Context())},
    })
}
```

Business logic returns typed errors; the HTTP layer translates them once, consistently. Nothing internal, such as a SQL error, stack trace or hostname, leaks into a response.

## 7. Versioning

Even with careful additive changes, you'll eventually need to make a breaking change. Versioning lets you do that without breaking existing clients.

### URL versioning

```http
GET /v1/charges/ch_123
GET /v2/charges/ch_123
```

Simple and visible. The downside is granularity: a new major version is a big event, and maintaining two complete API versions side by side is expensive. In practice, many APIs stay on `/v1` for a very long time and use other mechanisms for smaller changes.

### Date-based versions pinned per client

An approach popularized by Stripe: each breaking change gets a dated version (`2024-06-20`, `2024-10-28`). When a merchant first integrates, their account is pinned to the current version. They keep getting that behaviour until they explicitly upgrade, and individual requests can override it with a header.

Internally, the service implements only the latest version. A chain of small **version transformations** converts responses (and requests) between adjacent versions:

```text
Latest response ──► transform(2024-10-28 → 2024-06-20) ──► transform(2024-06-20 → 2024-02-01) ──► client on 2024-02-01
```

Each transformation is small and encapsulates exactly one change, like "before 2024-06-20, the `refunds` field was a list rather than an object." This keeps the core code clean while supporting many old versions.

### Whichever you choose

- **Make the version explicit in every request or every account.** Never let behaviour change silently.
- **Publish a changelog** with each breaking change, why it was made, and how to migrate.
- **Measure usage per version** so you know who would be affected by retiring one.
- **Deprecate slowly.** Announce, warn (for example with a `Deprecation` or `Sunset` response header), contact affected clients directly, then retire, over months, not weeks.

## 8. Design for Retries from Day One

Clients will retry. Networks drop responses, mobile apps lose signal, and well-written SDKs retry 5xx errors automatically. An API that moves money must make those retries safe.

That means:

- **Idempotency keys** on every non-idempotent `POST`: the client sends a unique key per operation, and the server returns the original result for repeats.
- **Clear retry guidance** in error responses: which errors are safe to retry and which aren't.
- **Request IDs** on every response, so a client and your support team can talk about the same request.

Idempotency keys are important enough to deserve their own post, which is next.

## 9. A Checklist

Before shipping a new public endpoint, I go through this:

- [ ] Resource-oriented, consistent with the rest of the API.
- [ ] State machine documented, including terminal states.
- [ ] Prefixed, opaque string IDs.
- [ ] Money as integer minor units with currency; timestamps in one format.
- [ ] Enums documented as open; SDKs handle unknown values.
- [ ] Structured errors with stable codes; HTTP status used consistently.
- [ ] Idempotency key support on any non-idempotent write.
- [ ] Pagination on every list endpoint (more on this later in the series).
- [ ] Every field reviewed for "would we regret exposing this?"
- [ ] Clear about what's guaranteed and what isn't (ordering, timing, ID format).

The last two matter most. Anything you expose, someone will depend on. It's much easier to add a field later than to remove one.

## Conclusion

A public API is a long-term promise:

- **Hyrum's Law** means clients depend on everything observable, so expose deliberately.
- **Resources and explicit state machines** give clients a predictable model.
- **Opaque, prefixed IDs** and consistent data conventions prevent whole classes of bugs.
- **A precise definition of breaking changes**, including defaults, validation and enum values, protects existing clients.
- **Structured errors** with stable codes tell clients what happened and whether to retry.
- **Versioning** lets you make the breaking changes you can't avoid without surprising anyone.

The goal isn't an API that never changes. It's one that can change without breaking the people who depend on it.

### What's next?

In Part 2, we'll look at the mechanism that makes retries safe:

**Idempotency Keys: Making Retries Safe**

We'll design an idempotency layer from scratch: key storage, request fingerprinting, concurrent duplicates, what to do with in-progress requests, and how long to keep keys.

---

*Further reading:*

- [Hyrum's Law](https://www.hyrumslaw.com/)
- [Stripe Blog: APIs as Infrastructure, Future-proofing Stripe with Versioning](https://stripe.com/blog/api-versioning)
- [Google API Design Guide: Resource-Oriented Design](https://cloud.google.com/apis/design/resources)
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
