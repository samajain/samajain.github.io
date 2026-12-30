---
title: "CAP, PACELC and What They Really Mean"
date: 2024-11-06T22:00:00-05:00
slug: cap-pacelc-and-what-they-really-mean
excerpt: "Why 'pick two of three' misreads the CAP theorem, what a network partition actually forces a system to choose, why CA systems don't really exist, and why PACELC's everyday trade-off between latency and consistency matters more than the partition case."
categories:
  - system-design
tags:
  - system-design
  - distributed-systems
  - consistency
  - databases
series: system-design-fundamentals
series_part: 12
---

{% include series.html %}

The CAP theorem is probably the most quoted and most misunderstood idea in distributed systems.

The popular version goes: "Consistency, Availability, Partition tolerance: pick two." It shows up in database marketing, in interviews, and in architecture docs that label one system "CP" and another "AP" as if that settled anything.

The trouble is that the popular version is wrong in ways that lead to bad decisions. You can't "pick" to give up partition tolerance. The theorem says nothing about latency, which is the trade-off you make thousands of times per second. And most real systems are neither purely CP nor purely AP: they make different choices for different operations.

In this post we'll look at what CAP actually says, why its everyday usefulness is limited, and why PACELC is a better tool for reasoning about real systems.

## 1. What CAP Actually Says

CAP was proposed by Eric Brewer in 2000 and formally proved by Seth Gilbert and Nancy Lynch in 2002. In the formal version, the three properties have precise meanings:

- **Consistency (C):** linearizability. Every read returns the most recent write, as if there were a single copy of the data and every operation happened at one instant.
- **Availability (A):** every request received by a non-failing node gets a non-error response. Not "most requests" and not "within some time," but every request, eventually.
- **Partition tolerance (P):** the system keeps operating even if the network drops or delays an arbitrary number of messages between nodes.

The theorem says: **when a network partition occurs, a system cannot be both consistent and available.** It has to choose.

That's it. It's a statement about behaviour **during a partition**, not a general menu of three properties.

## 2. Why "Pick Two" Is Misleading

### You can't opt out of partitions

Partitions aren't a design choice; they're something the network does to you. Switches fail, cables get cut, cloud availability zones lose connectivity, garbage collection pauses make a node look unreachable, misconfigured firewalls drop traffic. In any system running on more than one machine, partitions will happen.

So "CA" isn't a real option for a distributed system. A system that claims to be CA is really saying: "we assume partitions won't happen," and when they do, its behaviour is undefined. Usually it ends up either refusing requests (acting CP) or returning inconsistent data (acting AP) without having designed for either.

The honest framing is: **partitions will happen; when they do, do you sacrifice consistency or availability?**

### The definitions are stricter than people think

CAP's consistency is linearizability, a very strong guarantee. Many systems called "CP" don't provide it. And CAP's availability means **every** non-failing node responds. A system that keeps serving requests from the majority side of a partition but refuses requests on the minority side is not "available" in the CAP sense, even though most users experience it as up.

By these strict definitions, most real databases are neither C nor A in the CAP sense. That's one reason Martin Kleppmann and others have argued the CP/AP labels are mostly unhelpful.

### Choices are per operation, not per system

A real system makes many choices. The same database can offer strongly consistent reads at one cost and eventually consistent reads at another. A payments platform can refuse writes during a partition while still serving cached reads. Labelling the whole system "CP" or "AP" hides those choices.

## 3. What a Partition Forces You to Decide

Let's make it concrete. A brokerage runs its account database in two data centres, East and West, replicating to each other. The link between them fails. A customer in the West tries to sell shares.

The West node can't reach the East node. It has two options:

**Option 1: Refuse the request (choose consistency).** The West node doesn't know whether the East node has already processed a conflicting order, say a sale of the same shares from another session. It returns an error or waits until the partition heals. No inconsistency, but the customer can't trade.

**Option 2: Accept the request (choose availability).** The West node processes the sale locally. If the East node has also accepted a sale of the same shares, the customer has now sold shares they don't have. After the partition heals, the system must reconcile two conflicting histories.

For selling shares, moving money or authorizing a payment against a balance, the answer is almost always option 1, at least for the side of the partition that can't prove it's authoritative. The cost of an inconsistent outcome (an overdraft, a short sale the customer didn't intend, a double spend) is much higher than the cost of a brief error.

For other operations, the answer flips:

- Showing a portfolio's value: serve the last known value with a timestamp.
- Updating notification preferences: accept locally, reconcile later; last write wins is fine.
- Recording page views or analytics events: accept everywhere, merge later.

The point is that **the choice belongs to each operation, based on the cost of being wrong**, not to the database as a whole.

### The majority-quorum middle ground

Consensus-based systems like those built on Raft or Paxos take a structured version of option 1. During a partition, the side with a **majority** of nodes can keep electing a leader and accepting writes. The minority side can't. As we saw in the [Raft post](/2023/raft-consensus-protocol/), this guarantees there's never more than one leader accepting writes.

In CAP terms, the minority side is unavailable, so the system is "CP." In practical terms, if the majority side is where most clients can reach, the system stays up for most users during most partitions. This is why consensus-backed systems are the backbone of so much critical infrastructure.

## 4. PACELC: The Trade-off You Make Every Day

Partitions are relatively rare. A system might see a real partition a few times a year. But it makes a consistency decision on every single request.

Daniel Abadi's PACELC formulation captures this:

> If there is a **P**artition, choose between **A**vailability and **C**onsistency;
> **E**lse (normal operation), choose between **L**atency and **C**onsistency.

The "else" half is the important addition. Even with a perfectly healthy network, keeping replicas consistent costs latency:

- **Synchronous replication** waits for replicas to acknowledge a write before confirming it. Consistent, slower.
- **Asynchronous replication** confirms immediately and replicates afterwards. Fast, but reads from replicas may be stale.
- **Reading from the leader** guarantees fresh data, at the cost of leader load and possibly a longer network path.
- **Reading from the nearest replica** is fast and may return stale data.

Across regions, this trade-off becomes very large. A write that must be acknowledged by replicas in Toronto and Vancouver needs a cross-country round trip of roughly 60–70 ms before it can be confirmed. A write that's only acknowledged locally takes a few milliseconds. That difference is felt on every write, not just during failures.

Common systems, roughly classified:

| System (typical config) | During partition | Normal operation |
|---|---|---|
| Postgres, single leader + sync replica | Unavailable on minority/replica side for writes | Chooses consistency on leader; replicas trade consistency for latency |
| Spanner, CockroachDB | Majority side available, consistent | Consistency, paying latency (consensus round trips) |
| DynamoDB | Configurable | Eventually consistent reads by default (latency); strongly consistent reads optional |
| Cassandra | Availability (tunable) | Latency by default; consistency with higher quorum levels |

The useful question for each operation becomes two questions: **what happens during a partition, and what latency am I willing to pay for consistency the rest of the time?**

## 5. Applying It: A Payments Platform

Here's how I'd think about a few operations in a payments system.

**Authorizing a charge against a merchant's credit limit.** Needs consistency: two concurrent charges must not both pass a limit check that only one should pass. Route to the leader for that merchant's data; accept the extra latency. During a partition, fail requests that can't reach the leader. Errors are better than exceeding a limit.

**Recording the charge.** Must be durable before we acknowledge it. Use synchronous replication to at least one other zone; pay a millisecond or two. Losing an acknowledged charge on failover is not acceptable.

**Showing the merchant dashboard.** Can tolerate a few seconds of staleness. Read from replicas or a cache. During a partition, keep serving the last known data with a "last updated" indicator.

**Sending webhooks.** Must happen at least once; duplicates are acceptable if merchants deduplicate by event ID. Favour availability: queue locally and deliver when possible.

**Fraud signals and analytics.** Eventually consistent is fine. Accept everywhere, merge later.

Same platform, five different points on the spectrum. That's normal. Good designs make these choices explicit instead of inheriting them from a database default.

## 6. Common Mistakes

**Choosing a database by its CAP label.** "We need availability, so we chose an AP database" often ends with an application that silently accepts conflicting writes and has no plan to reconcile them. Availability without a conflict resolution strategy just postpones the problem.

**Assuming the database's guarantees extend to the system.** A linearizable database doesn't make the overall system linearizable if the application caches reads, reads from replicas, or writes to two stores without coordination.

**Ignoring latency until it's too late.** Teams adopt globally consistent multi-region databases for resilience and then discover that every write now costs 100 ms. That's PACELC's "else" branch, and it applies all the time, not just during failures.

**Treating partitions as rare enough to ignore.** Partial partitions, where some nodes can reach each other and others can't, and gray failures, where a node is slow but not dead, are more common than clean splits and harder to handle.

## Conclusion

CAP is a narrow but important result: **during a network partition, a distributed system must choose between consistency and availability.** It doesn't let you opt out of partitions, and it says nothing about normal operation.

PACELC fills that gap: **even without partitions, there's a constant trade-off between latency and consistency.** That trade-off shows up in every replication setting, every read routing decision and every multi-region design.

The practical lessons:

- Partitions will happen. Decide in advance what each operation does when they do.
- Make consistency decisions per operation, based on the cost of being wrong.
- For money movement, consistency usually wins, even at the cost of errors during partitions.
- For everything else, be deliberate about how much staleness is acceptable and what latency you're willing to pay to avoid it.

### What's next?

In Part 13, we'll look at the spectrum between "strongly consistent" and "eventually consistent":

**Consistency Models: From Linearizable to Eventual**

We'll walk through linearizability, sequential, causal and eventual consistency with concrete anomalies, and look at how to figure out which guarantee a feature actually needs.

---

*Further reading:*

- [Gilbert and Lynch: Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf)
- [Eric Brewer: CAP Twelve Years Later, How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
- [Daniel Abadi: Consistency Tradeoffs in Modern Distributed Database System Design](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- [Martin Kleppmann: Please Stop Calling Databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)
