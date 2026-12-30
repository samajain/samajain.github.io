---
title: "How to Approach a System Design Problem"
date: 2024-06-27T19:30:00-04:00
slug: how-to-approach-a-system-design-problem
excerpt: "A repeatable way to work through a system design problem: clarify requirements, put numbers on the constraints, sketch the happy path, then spend your time on the failure modes. Worked through with a payments API."
categories:
  - system-design
tags:
  - system-design
  - architecture
  - payments
series: system-design-fundamentals
series_part: 1
---

{% include series.html %}

Most system design discussions go wrong in the first five minutes.

Someone hears "design a payments API" and starts drawing boxes: a load balancer, a few services, a database, a queue. Twenty minutes later there is a diagram that looks reasonable and answers none of the questions that actually matter. How many payments per second? What happens when the card network times out? Can a merchant be charged twice?

Good design starts with questions, not components.

This post kicks off a series on system design fundamentals. Before we get into caching, replication, partitioning and the rest, it is worth having a repeatable way to approach a problem. The framework below is the one I use for real design reviews as well as whiteboard sessions. I'll work through it with a running example: **an API that lets merchants charge their customers' cards.**

## 1. Clarify What the System Must Do

Start with functional requirements: the operations the system supports.

For a payments API, a first pass might be:

- A merchant can create a charge for an amount and currency against a card.
- A merchant can retrieve the status of a charge.
- A merchant can refund a charge, fully or partially.
- A merchant receives a notification when a charge succeeds or fails.

Then, deliberately, cut scope. What is out of scope for this conversation? Disputes, payouts to merchants, fraud scoring, multi-currency settlement? Each of these is a system in its own right. Naming what you are **not** designing is as important as naming what you are.

The output of this step should fit on a sticky note. If the list is long, you are designing too much at once.

## 2. Clarify the Qualities That Shape the Design

Non-functional requirements decide the architecture far more than features do. Two systems with identical APIs can look completely different depending on these answers:

| Question | Why it matters |
|---|---|
| How many requests per second, average and peak? | Decides whether one database is enough or you need partitioning. |
| What latency does the caller expect? | Decides what can happen synchronously and what must be async. |
| How available must it be? | 99.9% allows ~43 minutes of downtime a month; 99.99% allows ~4. |
| What consistency does the business need? | A balance must never be wrong; a "recent activity" feed can lag. |
| How much data, and for how long? | Financial records often must be kept for years. |
| What are the consequences of a bug? | A dropped analytics event is annoying. A double charge is a support ticket, a refund, and lost trust. |

For our payments API, the answers lean in a clear direction:

- **Correctness over availability for writes.** It is better to return an error than to charge a card twice.
- **Ambiguity is the enemy.** Every charge must end in a known state: succeeded, failed, or pending with a way to resolve it.
- **Latency matters, but within reason.** A checkout page can tolerate a second or two; it cannot tolerate thirty.
- **Durability is non-negotiable.** A charge the merchant was told succeeded must never be lost.

Writing these down early gives you a way to judge every later decision. When someone proposes an eventually consistent store for charges, you can point back to this list.

## 3. Put Numbers on It

Rough numbers turn vague requirements into constraints. You do not need precision; you need the right order of magnitude.

Suppose the business expects 50 million charges a day, with peak traffic around Black Friday at 10x the daily average:

```text
50,000,000 charges / 86,400 seconds  ≈ 580 charges/sec average
Peak (10x)                           ≈ 5,800 charges/sec

Each charge record ≈ 2 KB (with metadata and audit fields)
50M × 2 KB = 100 GB/day ≈ 36 TB/year
```

These numbers already rule things in and out:

- 580 writes per second is comfortable for a single well-tuned relational database. 5,800 at peak is possible but leaves little headroom, so we should plan for partitioning or at least know how we would add it.
- 36 TB a year means the hot path cannot scan historical data. We need indexes designed around recent lookups and an archival strategy.
- Every charge calls a card network, which might take hundreds of milliseconds. At 5,800 charges per second and 500 ms each, Little's Law says we have about 2,900 calls in flight at any moment. That is a concurrency and connection-pool question, not just a throughput one.

The next post in this series covers estimation in more depth. The point here is that numbers should come before boxes.

## 4. Define the Interface

Before drawing internals, define the contract. An API is the part of the system that is hardest to change later, because other people build on it.

```http
POST /v1/charges
Idempotency-Key: 4f9d6b0e-8a51-4c43-9b0c-1e6a2c7d3f10

{
  "amount": 12500,
  "currency": "cad",
  "source": "card_tok_9x8y7z",
  "description": "Order #48213"
}
```

```json
{
  "id": "ch_3NzK8q",
  "status": "succeeded",
  "amount": 12500,
  "currency": "cad",
  "created": 1719525000
}
```

Several design decisions are already visible:

- **Amounts are integers in the smallest currency unit.** Never use floating point for money. `0.1 + 0.2` is not `0.3` in IEEE 754.
- **The client sends an idempotency key.** If the network drops the response and the merchant retries, the server can return the original result instead of charging again.
- **Status is explicit.** The response says what happened, not just that the request was accepted.

Write down the core data model at the same time:

```text
Charge
  id               string   (unique, generated server-side)
  merchant_id      string
  amount           int64    (minor units)
  currency         string   (ISO 4217)
  status           enum     (pending, succeeded, failed)
  idempotency_key  string   (unique per merchant)
  network_ref      string   (reference from the card network)
  created_at       timestamp
  updated_at       timestamp
```

## 5. Sketch the Happy Path

Now draw the simplest architecture that satisfies the requirements:

```text
   Merchant
      |
      v
 +-----------+       +----------------+
 |    API    |------>|  Charges DB    |
 |  Service  |       |  (Postgres)    |
 +-----------+       +----------------+
      |
      v
 +-----------+       +----------------+
 |  Network  |------>|  Card Network  |
 |  Adapter  |       |  (external)    |
 +-----------+       +----------------+
      |
      v
 +-----------+       +----------------+
 |  Outbox / |------>|   Webhook      |
 |  Events   |       |   Delivery     |
 +-----------+       +----------------+
```

Walk through a single request:

1. The API authenticates the merchant and validates the request.
2. It checks the idempotency key. If the key was seen before, it returns the stored result.
3. It inserts a charge in `pending` state.
4. It calls the card network with a timeout.
5. It updates the charge to `succeeded` or `failed` and writes an event to the outbox in the same transaction.
6. A separate process delivers the event to the merchant's webhook.

Keep this diagram boring. Resist adding caches, queues and microservices until a requirement forces you to. Every component you add is something that can fail.

## 6. Spend Most of Your Time on Failure Modes

The happy path is the easy part. The design is really decided by what happens when things go wrong. Walk the request path again and ask "what if this step fails?" at each arrow.

**What if the merchant's request times out?** They will retry. The idempotency key ensures the retry returns the same charge rather than creating a new one.

**What if the database write in step 3 succeeds but the process crashes before calling the network?** The charge sits in `pending` forever. We need a reconciler that finds stale pending charges and resolves them, either by retrying safely or by marking them failed.

**What if the card network times out?** This is the hardest case. A timeout does not mean the charge failed. The network may have approved it, and the response was lost. Retrying blindly could charge the customer twice. Marking it failed could mean we took money and told the merchant we didn't. The correct answer is to keep the charge `pending` and query the network for the outcome using a reference we sent with the original request.

**What if the webhook endpoint is down?** Retry delivery with exponential backoff for hours or days, and let merchants fetch the charge status directly so webhooks are a convenience, not the only source of truth.

**What if the database is unavailable?** Fail the request. For a payments write path, returning a clear error is better than accepting a charge we cannot durably record.

This step is where you find the real design: reconcilers, idempotency, timeouts, outboxes and state machines. None of these were obvious from the feature list.

## 7. Deep Dive Where the Risk Is

You cannot design everything in depth. Pick the two or three areas where a mistake would be most expensive and go deep on those.

For a payments API, I would spend time on:

- **The charge state machine.** Which transitions are allowed, who can trigger them, and what happens on a conflicting update. A charge must never go from `failed` to `succeeded` without an explicit, audited reason.
- **Idempotency semantics.** How long keys are kept, what happens if the same key arrives with a different request body, and how two concurrent requests with the same key are handled.
- **Data partitioning.** If one database is not enough at peak, partition by merchant. Most queries are scoped to a single merchant, so this keeps them on one shard.

Areas I would deliberately not go deep on in a first pass: the exact load balancer configuration, the logging stack, or which cloud provider to use. They matter, but they rarely change the shape of the design.

## 8. State the Trade-offs Out Loud

Every design gives something up. Make the trade-offs explicit so others can challenge them:

- We chose a relational database for charges because we need transactions and strong consistency. We give up some write scalability and will need to partition by merchant later.
- We keep charges `pending` on network timeouts. This means merchants occasionally see a pending state, but we never double charge or lie about an outcome.
- We deliver webhooks asynchronously. Merchants get notifications slightly later, but a slow merchant endpoint cannot slow down our charge API.

A design without stated trade-offs usually means the trade-offs were not considered.

## Putting It Together

The framework, in order:

1. **Requirements:** what the system does, and what it doesn't.
2. **Qualities:** scale, latency, availability, consistency, durability, cost of bugs.
3. **Numbers:** rough estimates that rule options in and out.
4. **Interface:** the API and core data model.
5. **Happy path:** the simplest architecture that works.
6. **Failure modes:** walk every arrow and ask what breaks.
7. **Deep dives:** spend your time where mistakes are expensive.
8. **Trade-offs:** say what you gave up and why.

It works for a 45-minute interview and for a two-week design doc. The difference is depth, not order.

## Conclusion

System design is less about knowing the right components and more about asking the right questions in the right order. The components (load balancers, caches, queues, replicas) are tools. Requirements and failure modes tell you which tools you need.

For systems that move money, this discipline matters even more. The consequences of a wrong answer are not slow pages. They are double charges, lost payments and reconciliation nightmares.

### What's next?

In Part 2, we'll make step 3 concrete:

**Back-of-the-Envelope Estimation for Engineers**

We'll turn traffic assumptions into requests per second, storage and bandwidth, and look at the latency numbers every backend engineer should know.

---

*Further reading:*

- [Stripe API Reference: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
- [Designing Data-Intensive Applications, Martin Kleppmann](https://dataintensive.net/)
- [Google SRE Book: Embracing Risk](https://sre.google/sre-book/embracing-risk/)
