---
title: "Consistency Models: From Linearizable to Eventual"
date: 2024-11-20T19:15:00-05:00
slug: consistency-models-linearizable-to-eventual
excerpt: "Linearizable, sequential, causal and eventual consistency explained through the anomalies each one allows, plus the session guarantees users actually notice, how consistency differs from transaction isolation, and a practical way to decide what each feature needs."
categories:
  - system-design
tags:
  - system-design
  - distributed-systems
  - consistency
  - databases
series: system-design-fundamentals
series_part: 13
---

{% include series.html %}

"Is it consistent?" is a question with many possible answers.

When someone says a system is "strongly consistent," they might mean that every read sees the latest write, everywhere, instantly. Or that operations appear in some total order. Or that transactions don't interfere with each other. When someone says "eventually consistent," they might mean replicas converge within milliseconds, or within hours, or that they converge at all.

These aren't pedantic distinctions. They determine whether a customer can withdraw the same money twice, whether a reply can appear before the message it replies to, and whether a trader sees their own order after placing it.

In the last post we looked at CAP and PACELC, which frame consistency as a trade-off against availability and latency. In this post we'll look at the spectrum of consistency models in between, described by the anomalies each one allows. That's the most practical way to understand them: a consistency model is defined by what it **prevents**.

## 1. The Spectrum

From strongest to weakest, the models we'll cover:

```text
Strongest
   |   Linearizable     - behaves like one copy; real-time order respected
   |   Sequential       - one total order everyone agrees on; not necessarily real-time
   |   Causal           - cause-and-effect order preserved; concurrent ops may differ
   |   Session          - guarantees within one client's session
   |   Eventual         - replicas converge if writes stop
Weakest
```

Stronger models are easier to reason about and more expensive to provide: more coordination, more latency, less availability during partitions. Weaker models are cheaper and push more of the reasoning onto the application.

## 2. Linearizability

**Definition:** the system behaves as if there were a single copy of the data, and every operation takes effect atomically at some instant between when it starts and when it completes.

The key consequence: **once a write completes, every subsequent read, from any client, anywhere, sees it** (or something newer). And once any client has read a new value, no client can later read an older one.

Example of a **linearizability violation**:

```text
Time ──────────────────────────────────────────────────►

Client A:  write(balance = 50) ──── done
Client B:                              read() → 50
Client C:                                  read() → 100   ✗
```

Client C started reading after Client B had already seen 50. Under linearizability, C must see 50 too. Seeing 100 means C read from a stale replica.

### Where linearizability matters

Linearizability is what you need when correctness depends on a single, up-to-date answer:

- **Balance and limit checks before a debit.** If two withdrawal requests read the balance from different replicas, both can see enough money.
- **Uniqueness.** Two users registering the same username, two payments claiming the same idempotency key.
- **Locks and leader election.** If two nodes can both believe they hold a lock, the lock is useless.
- **Order state transitions.** An order must not be both cancelled and filled because two services saw different states.

### How it's achieved

Linearizable operations require coordination. Common approaches:

- **A single leader** for the data, with reads and writes going to it. Simple, and limited by one node.
- **Consensus** (Raft, Paxos) for writes, with linearizable reads via the leader, leader leases, or a quorum check.
- **Atomic conditional writes** on a linearizable store, like compare-and-set:

```sql
UPDATE accounts
   SET balance = balance - 2500,
       version = version + 1
 WHERE id = 42
   AND version = 17
   AND balance >= 2500;
-- 0 rows updated → someone else changed the account first; re-read and retry
```

Note what linearizability **doesn't** guarantee: it applies to individual operations on individual objects. It doesn't make a multi-step workflow atomic. That's the job of transactions, which we'll get to.

## 3. Sequential Consistency

**Definition:** all operations appear in a single total order that every client agrees on, and each client's operations appear in the order that client issued them. But that order doesn't have to match real time.

The difference from linearizability is subtle: in the example above, sequential consistency would allow Client C to read 100, **as long as every client agrees C's read happened "before" A's write** in the global order, and C never later sees 100 after seeing 50.

Sequential consistency is mostly important in hardware memory models and some coordination systems. ZooKeeper, for example, provides sequentially consistent reads by default; to get the latest value, a client issues a `sync` before reading. For application design, it's mainly useful as a reminder that "everyone agrees on the order" and "everyone sees the latest value" are different properties.

## 4. Causal Consistency

**Definition:** if one operation could have influenced another, every client sees them in that order. Operations that are **concurrent**, meaning neither could have influenced the other, may be seen in different orders by different clients.

"Could have influenced" means:

- The same client did A before B.
- B read a value written by A.
- Transitively: A influenced X, X influenced B.

Example of a **causal violation**:

```text
Client A:  post("Transfer of $500 initiated")
Client B:  reads A's post, then posts("Received, thanks!")
Client C:  sees "Received, thanks!" ... then "Transfer of $500 initiated"   ✗
```

Client B's reply was caused by A's post. Showing the reply first is a causal violation. In a brokerage, a similar violation could show a trade execution before the order that produced it, or a "funds available" notification before the deposit it refers to.

Causal consistency is attractive because it's the **strongest model that can remain available during partitions**. It doesn't require global coordination: each operation only needs to wait for the operations it depends on, not for everything. Systems typically track dependencies with version vectors, or pass "I've seen up to here" tokens between services.

What causal consistency doesn't prevent: two concurrent withdrawals from the same account on different replicas. Neither caused the other, so both can succeed, and the balance goes negative. Causal consistency is great for preserving the meaning of related events; it's not enough for invariants.

## 5. Session Guarantees

Many anomalies users actually notice come down to four guarantees within a single client session. They're weaker than causal consistency overall, but they cover the most visible problems.

| Guarantee | Prevents | Example |
|---|---|---|
| **Read your writes** | Not seeing your own write | Customer deposits $500, refreshes, deposit is missing |
| **Monotonic reads** | Seeing time go backwards | A transaction appears, then disappears on the next refresh |
| **Monotonic writes** | Your writes applied out of order | "Set limit to $1,000" then "set limit to $500" end up as $1,000 |
| **Writes follow reads** | A write ordered before what it was based on | Approving a transaction you saw, on a replica that hasn't seen the transaction yet |

We saw the first two in the replication post. These guarantees are usually implemented by routing (pin a session to a replica, or read from the leader after a write) or by carrying a version token with the session and only reading from replicas that have caught up to it.

Session guarantees are often the sweet spot for user-facing reads: cheap to provide, and they eliminate the anomalies customers screenshot and send to support.

## 6. Eventual Consistency

**Definition:** if no new writes are made, all replicas eventually return the same value.

That's a very weak promise. It says nothing about:

- **How long** "eventually" is.
- **What values** you might read in the meantime, including older values after newer ones.
- **How conflicts are resolved** when concurrent writes happen.

In practice, well-run eventually consistent systems converge in milliseconds most of the time. But "most of the time" is doing a lot of work. During failures, overload or partitions, the window grows.

Eventual consistency is a good fit when stale or temporarily divergent data is harmless, or when it can be merged:

- Analytics counters, page views, activity metrics.
- Search indexes and recommendation data.
- Caches and read models derived from a source of truth.
- Monthly statements generated from settled data.

It's a poor fit for anything where acting on a stale value causes harm you can't undo.

The important design question with eventual consistency isn't "is staleness possible?" It always is. It's **"what happens when two replicas accept conflicting writes, and who resolves it?"** If the answer is "last write wins," be sure losing the other write is acceptable.

## 7. Consistency vs Isolation

One more distinction causes a lot of confusion. **Consistency models** (as above) describe how operations on individual objects relate across replicas and clients. **Transaction isolation levels** describe how concurrent transactions, each touching multiple objects, interfere with each other.

- **Serializability** (an isolation property) means transactions behave as if executed one at a time in **some** order. It doesn't require that order to match real time.
- **Linearizability** (a consistency property) means single operations respect real-time order. It doesn't group operations into transactions.
- **Strict serializability** combines both: transactions behave as if executed one at a time, in an order consistent with real time. This is what Spanner calls external consistency, and it's the strongest practical guarantee.

The distinction matters in practice. A database can be serializable but serve stale reads from a replica, which means a transaction can be perfectly isolated and still act on old data. And a linearizable key-value store won't stop two multi-step workflows from interleaving in ways that break an invariant.

The "C" in ACID is different again: it means the application's invariants hold before and after each transaction, which is really a property of the application using atomicity and isolation correctly. Three different meanings of one word.

We'll go deeper into isolation levels and the anomalies they allow (lost updates, write skew, phantoms) in a later post on transactions.

## 8. Choosing the Right Model

For each piece of data or operation, ask:

1. **What decision is made using this read?** If it authorizes moving money, placing an order or granting access, you probably need linearizability or a transaction against the source of truth.
2. **What is the cost of acting on stale data?** Annoyance (a dashboard a few seconds old) or harm (an overdraft)?
3. **Do users see their own changes?** Then you need at least read-your-writes and monotonic reads.
4. **Do related events need to stay in order?** Then you need causal consistency, or at least ordering per entity, like per account or per order.
5. **Can concurrent writes be merged?** If yes, eventual consistency with a merge strategy works. If no, you need coordination.

Applied to a brokerage:

| Operation | Model | Why |
|---|---|---|
| Buying power check before an order | Linearizable / transaction on leader | Prevents spending the same cash twice |
| Order state transitions | Linearizable per order | Prevents filled-and-cancelled |
| Customer's order history after placing an order | Read your writes | Customer must see their own order |
| Trade confirmations and notifications | Causal / per-account ordering | Fill must not appear before order |
| Portfolio value on home screen | Eventual, bounded staleness | Display only, with timestamp |
| Monthly statements | Eventual (from settled data) | Generated after the fact |

## Conclusion

Consistency is a spectrum, and each model is defined by the anomalies it prevents:

- **Linearizable:** behaves like a single copy in real time. Needed for checks that authorize actions, uniqueness and locks.
- **Sequential:** a single agreed order, not necessarily real time.
- **Causal:** cause before effect; concurrent operations can differ. Strongest model that stays available during partitions.
- **Session guarantees:** read your writes, monotonic reads and writes. Cheap and highly visible to users.
- **Eventual:** replicas converge eventually; you must handle staleness and conflicts.

And separately, **isolation levels** govern how multi-object transactions interact.

The skill isn't memorizing definitions. It's looking at each feature and asking what would go wrong if a read were stale or two writes were reordered, then paying for exactly the guarantee that prevents it.

### What's next?

In Part 14, we'll look at the systems that move events between services:

**Message Queues vs Event Streams**

We'll compare queue-based brokers with log-based streams, look at retention, replay, consumer groups and ordering, and see when each one fits.

---

*Further reading:*

- [Jepsen: Consistency Models](https://jepsen.io/consistency)
- [Herlihy and Wing: Linearizability, A Correctness Condition for Concurrent Objects](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
- [Doug Terry et al.: Session Guarantees for Weakly Consistent Replicated Data](https://www.cs.cornell.edu/courses/cs734/2000FA/cached%20papers/SessionGuaranteesPDIS_1.html)
- [Peter Bailis: Linearizability versus Serializability](http://www.bailis.org/blog/linearizability-versus-serializability/)
