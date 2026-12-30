---
title: "REST vs gRPC vs GraphQL"
date: 2025-04-08T21:00:00-04:00
slug: rest-vs-grpc-vs-graphql
excerpt: "What each API style is actually good at: REST for public, cacheable, widely integrated APIs; gRPC for typed, low-latency service-to-service calls with deadlines; GraphQL for client-shaped reads. Schema evolution rules, error models, retries and idempotency in each, and why a payments platform usually ends up with all three."
categories:
  - backend
tags:
  - api-design
  - grpc
  - architecture
  - backend
series: backend-engineering-essentials
series_part: 8
---

{% include series.html %}

Debates about API styles tend to be framed as a contest: REST is outdated, gRPC is faster, GraphQL is more flexible. Pick the winner and standardize on it.

In practice, these three styles solve different problems for different clients. A public payments API used by thousands of merchants in dozens of languages has different needs from an internal call between the payments and ledger services on the same network, and both differ from a mobile app that needs one screen's worth of data over a slow connection.

In this post we'll look at what each style is good at, where each one hurts, and how they fit together in a real system.

## 1. REST

REST, as most teams practice it, means resource-oriented HTTP APIs with JSON bodies: nouns in URLs, HTTP methods for operations, HTTP status codes for outcomes.

```http
POST /v1/refunds
Idempotency-Key: 5c1f...
Content-Type: application/json

{"charge": "ch_3NzK8q", "amount": 5000}
```

**Strengths:**

- **Universal.** Every language, platform and tool speaks HTTP and JSON. A merchant can test your API with `curl` in a minute.
- **Uses HTTP's semantics.** Methods carry meaning (`GET` is safe, `PUT` and `DELETE` are idempotent), status codes are understood by proxies and clients, and `GET` responses can be cached by browsers, CDNs and gateways.
- **Easy to debug.** Human-readable payloads, visible in any proxy or log.
- **Mature ecosystem** for documentation (OpenAPI), gateways, rate limiting and monitoring.

**Weaknesses:**

- **No enforced schema by default.** OpenAPI helps, but nothing stops the server from drifting from its spec unless you generate code or test against it.
- **Over-fetching and under-fetching.** A client may need three requests to build one screen, or get a large object when it needs two fields.
- **JSON is verbose and relatively slow** to parse compared to binary formats. Usually irrelevant for public APIs; noticeable in high-volume internal traffic.
- **Conventions vary.** "REST" covers a wide range of styles, so every API is a little different.

REST is the default choice for **public APIs**. For a payments platform, where merchants integrate from every imaginable stack and expect to read the docs, try a request and be done, nothing else comes close in reach.

## 2. gRPC

gRPC is a remote procedure call framework. You define services and messages in Protocol Buffers, generate client and server code, and call remote methods as if they were local functions, over HTTP/2.

```protobuf
syntax = "proto3";

package ledger.v1;

message Money {
  int64 amount = 1;    // minor units
  string currency = 2; // ISO 4217
}

message PostEntryRequest {
  string account_id = 1;
  Money amount = 2;
  string idempotency_key = 3;
  string reference = 4;
}

message PostEntryResponse {
  string entry_id = 1;
  Money new_balance = 2;
}

service Ledger {
  rpc PostEntry(PostEntryRequest) returns (PostEntryResponse);
  rpc GetBalance(GetBalanceRequest) returns (Money);
  rpc StreamEntries(StreamEntriesRequest) returns (stream Entry);
}
```

**Strengths:**

- **Strongly typed contracts** with generated clients in many languages. A field type mismatch is a compile error, not a production incident.
- **Efficient.** Protobuf is compact and fast to encode and decode; HTTP/2 multiplexes many calls over one connection.
- **Deadlines are built in.** A client sets a deadline, it's sent with the request, and servers can propagate the remaining time to their own downstream calls. This is exactly the deadline propagation we discussed in the [timeouts post](/2024/timeouts-and-retries-fundamentals/), provided by the framework.
- **Streaming** in both directions, useful for market data feeds, event subscriptions or large result sets.
- **Standard status codes** (`OK`, `INVALID_ARGUMENT`, `NOT_FOUND`, `UNAVAILABLE`, `DEADLINE_EXCEEDED`, ...) with clear retry semantics.

In Go, deadline and status handling look like this:

```go
ctx, cancel := context.WithTimeout(ctx, 300*time.Millisecond)
defer cancel()

resp, err := ledgerClient.PostEntry(ctx, &ledgerv1.PostEntryRequest{
    AccountId:      accountID,
    Amount:         &ledgerv1.Money{Amount: -2500, Currency: "CAD"},
    IdempotencyKey: chargeID, // stable across retries
    Reference:      chargeID,
})
if err != nil {
    switch status.Code(err) {
    case codes.FailedPrecondition:
        return ErrInsufficientFunds // definitive; don't retry
    case codes.Unavailable, codes.DeadlineExceeded:
        // Outcome unknown. Safe to retry only because of the idempotency key.
        return fmt.Errorf("ledger unavailable: %w", err)
    default:
        return err
    }
}
```

**Weaknesses:**

- **Not browser-native.** Browsers can't speak raw gRPC; you need gRPC-Web or a protocol like Connect, plus a proxy or compatible server.
- **Harder to debug by hand.** Binary payloads need tools like `grpcurl` and reflection or descriptor files.
- **Load balancing needs care.** Long-lived HTTP/2 connections defeat connection-level (L4) load balancing, as we saw in the [load balancing post](/2024/load-balancing-l4-l7-and-algorithms/). You need L7 proxies or client-side balancing.
- **Generated code and toolchains** add build complexity, especially across many languages.

gRPC is a strong default for **internal service-to-service communication**, especially in polyglot environments with high call volumes and strict latency budgets.

### Schema evolution in Protobuf

Protobuf has clear rules for compatible evolution, and following them is essential:

- **Fields are identified by number, not name.** Renaming a field is wire-compatible; changing its number is not.
- **Never reuse a field number.** When removing a field, mark its number (and name) as `reserved` so nobody reuses it by accident.
- **Adding fields is safe.** Old clients ignore unknown fields; new clients see defaults for fields old servers don't send.
- **Changing a field's type is generally unsafe,** with a few narrow exceptions.
- **proto3 fields have default values,** so "zero" and "not set" are indistinguishable for scalars unless you use `optional` or wrapper types. For money, the difference between "amount is 0" and "amount wasn't provided" matters; use `optional` or a message type.
- **Enums need an `UNSPECIFIED = 0` value,** and clients should handle unknown values, just like the open enums we discussed in Part 1.

```protobuf
message Charge {
  reserved 4;                 // was: string legacy_status
  reserved "legacy_status";

  string id = 1;
  Money amount = 2;
  ChargeStatus status = 3;
  optional string description = 5;
}
```

Tools like `buf` can check every change for breaking changes in CI, which is worth doing from the start.

## 3. GraphQL

GraphQL lets the client describe exactly the data it wants, in one request, against a typed schema:

```graphql
query AccountScreen($id: ID!) {
  account(id: $id) {
    balance { amount currency }
    positions(first: 10) {
      symbol
      quantity
      marketValue { amount currency }
    }
    recentActivity(first: 5) {
      type
      amount { amount currency }
      createdAt
    }
  }
}
```

**Strengths:**

- **Client-shaped responses.** One round trip, exactly the fields needed. Great for mobile clients on slow networks and for screens that combine data from many services.
- **Strong, introspectable schema** with excellent tooling for frontend developers.
- **Evolves by addition.** New fields don't affect existing queries; deprecated fields can be tracked by actual usage.
- **Decouples frontend iteration from backend releases,** within what the schema already exposes.

**Weaknesses:**

- **Server-side complexity.** Each field has a resolver; naive implementations make one database query per item (the N+1 problem). You need batching (dataloaders) and careful resolver design.
- **Unbounded cost.** Clients can write deeply nested or very broad queries. You need query depth and complexity limits, timeouts and often an allow-list of known queries (persisted queries) to protect the backend.
- **HTTP caching mostly doesn't apply,** since queries are usually `POST`s to a single endpoint. Caching moves to the client or a specialized layer.
- **Errors are unconventional.** Responses often return `200 OK` with an `errors` array, and partial success is normal. Monitoring and alerting have to understand that.
- **Mutations still need idempotency.** GraphQL doesn't change the fundamentals: a mutation that creates a payment needs an idempotency key just like a REST `POST`.

GraphQL shines as an **aggregation layer for first-party clients**: the web and mobile apps your own teams build. It's used for some public APIs (GitHub and Shopify are well-known examples), but for public payment APIs, where predictability, caching and simplicity for integrators matter most, REST remains far more common.

## 4. Side by Side

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Contract | Optional (OpenAPI) | Required (Protobuf) | Required (GraphQL schema) |
| Payload | JSON (text) | Protobuf (binary) | JSON (text) |
| Transport | HTTP/1.1 or 2 | HTTP/2 | Usually HTTP POST |
| Browser support | Native | Needs gRPC-Web / Connect | Native |
| HTTP caching | Yes (`GET`) | No | Limited |
| Streaming | Limited (SSE, chunked) | Built in, bidirectional | Subscriptions (varies) |
| Deadlines | Custom headers | Built in, propagated | Custom |
| Retry semantics | HTTP methods + status codes | Status codes | Custom; partial results |
| Debuggability | Excellent | Needs tools | Good, with tooling |
| Best fit | Public APIs | Internal service calls | First-party client aggregation |

## 5. Retries and Idempotency Across Styles

Regardless of style, the fundamentals from earlier in this series still apply:

- **REST:** `GET`, `PUT` and `DELETE` are idempotent by definition; `POST` needs an idempotency key. Status codes tell clients what's retryable.
- **gRPC:** status codes like `UNAVAILABLE` signal retryable failures, and gRPC supports retry policies configured per method. But the framework can't know whether your `PostEntry` is safe to repeat. Only enable automatic retries for methods that are idempotent or carry an idempotency key.
- **GraphQL:** queries can be retried freely; mutations need idempotency keys passed as arguments. Partial failures in a single response complicate retries: you may need to retry only the failed part.

The protocol doesn't make operations safe to retry. Your design does.

## 6. How It Fits Together

A typical brokerage or payments platform ends up with all three, each where it fits:

```text
 Merchants / partners        Mobile & web apps          Internal tools
         |                          |                         |
   [REST public API]         [GraphQL BFF]              [REST / GraphQL]
         |                          |                         |
         +--------------------------+-------------------------+
                                    |
                     gRPC between internal services
                                    |
        [Payments]  [Ledger]  [Accounts]  [Risk]  [Market data (streaming)]
```

- **Public REST API** for merchants and partners: stable, versioned, documented, idempotent, with webhooks for events.
- **gRPC internally** for typed, fast, deadline-aware calls between services, with streaming where it helps (market data, event feeds).
- **GraphQL (or a REST BFF)** for first-party apps, aggregating data from many internal services into exactly what each screen needs.

Some teams use gRPC for internal services and generate the public REST API from the same Protobuf definitions using gRPC-Gateway or similar tools. That keeps one source of truth for the contract, at the cost of making the public API's shape follow internal service design, which isn't always what external developers want.

## 7. Choosing

Questions that usually settle it:

1. **Who are the clients?** External developers in many languages → REST. Your own services → gRPC. Your own frontends with varied data needs → GraphQL or a BFF.
2. **How much does efficiency matter?** Thousands of internal calls per request path → gRPC's efficiency adds up. A few public calls per checkout → JSON's overhead is irrelevant.
3. **Do you need streaming?** gRPC handles it natively.
4. **Do you need HTTP caching?** REST.
5. **How important is ease of integration and debugging?** For public APIs, it's the most important property of all.
6. **What does your team already run well?** Operating a GraphQL gateway or a gRPC mesh is real work. A well-run REST API beats a poorly run gRPC one.

## Conclusion

REST, gRPC and GraphQL aren't competitors so much as tools for different boundaries:

- **REST** is universal, cacheable and easy to integrate. Best for public APIs.
- **gRPC** is typed, efficient and deadline-aware, with clear schema evolution rules. Best for internal service-to-service calls.
- **GraphQL** lets clients shape responses and aggregates many services. Best for first-party frontends, with guardrails on query cost.
- **None of them** make operations idempotent or retries safe on their own.

Choose by boundary and client, not by fashion, and expect a mature system to use more than one.

### What's next?

In Part 9, we'll look at the other direction of API communication, where your platform calls your clients:

**Designing Reliable Webhooks**

We'll cover delivery guarantees, retries and backoff, signing and replay protection, ordering, and how to keep one slow merchant endpoint from affecting everyone else.

---

*Further reading:*

- [gRPC Documentation: Deadlines](https://grpc.io/docs/guides/deadlines/)
- [Protocol Buffers: Updating a Message Type](https://protobuf.dev/programming-guides/proto3/#updating)
- [GraphQL: Best Practices](https://graphql.org/learn/best-practices/)
- [Google API Design Guide](https://cloud.google.com/apis/design)
