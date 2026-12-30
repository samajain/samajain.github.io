---
title: "Replication: Leader-Follower, Multi-Leader and Leaderless"
date: 2024-09-30T19:50:00-04:00
slug: replication-leader-follower-multi-leader-leaderless
excerpt: "How the three replication models handle writes, failover and conflicts. Synchronous vs asynchronous replication, what failover can silently lose, and the replica-lag anomalies users actually notice, like a deposit that appears and then disappears."
categories:
  - system-design
tags:
  - system-design
  - databases
  - replication
  - distributed-systems
series: system-design-fundamentals
series_part: 9
---

{% include series.html %}

A customer deposits $500, sees it on the confirmation screen, refreshes their account page, and the deposit is gone. They refresh again and it's back.

Nothing was lost. The confirmation came from the primary database, the first refresh hit a replica that was 800 ms behind, and the second refresh hit a replica that had caught up. But try explaining that to a customer who just watched $500 vanish.

Replication, keeping copies of the same data on multiple machines, is fundamental to almost every production database. It gives us durability, availability and read scaling. It also introduces a whole family of subtle behaviours that are easy to miss in testing and very visible to users.

In this post we'll look at the three main replication models, the trade-off between synchronous and asynchronous replication, what can go wrong during failover, and the consistency anomalies that replica lag causes.

## 1. Why Replicate

Replication serves three different goals, and it helps to be clear which ones you need:

- **Durability:** if a disk or machine dies, the data still exists elsewhere.
- **Availability:** if the primary fails, another node can take over.
- **Read scaling:** spread read traffic across several copies.

A fourth goal sometimes appears: **latency**, by putting copies close to users in different regions.

These goals pull in different directions. Synchronous replication is great for durability and bad for write latency. Many read replicas help read scaling and increase the chance of reading stale data. Most of replication design is choosing which trade-off to accept.

## 2. Leader-Follower Replication

This is by far the most common model, used by PostgreSQL, MySQL, MongoDB replica sets, and many others.

```text
              writes
                |
                v
           +---------+
           | Leader  |
           +---------+
           /    |    \
   replication stream (WAL / binlog)
         /      |      \
        v       v       v
   +--------+ +--------+ +--------+
   |Follower| |Follower| |Follower|
   +--------+ +--------+ +--------+
        ^          ^          ^
        |        reads        |
```

- All writes go to one node, the **leader** (or primary).
- The leader records changes in a log and streams it to **followers** (replicas).
- Followers apply changes in the same order.
- Reads can go to the leader or to followers.

Because all writes go through one node, there are no write conflicts. The leader defines a single order of changes. That simplicity is why this model dominates.

### Synchronous vs asynchronous

The key setting is when the leader considers a write committed.

**Asynchronous:** the leader commits locally and acknowledges the client immediately. Followers catch up shortly after.

- Fast writes, unaffected by slow followers.
- If the leader dies before a follower receives the latest changes, **those acknowledged writes are lost**.

**Synchronous:** the leader waits until at least one follower confirms it has the change before acknowledging.

- An acknowledged write survives the loss of the leader.
- Write latency now includes a network round trip to the follower.
- If the synchronous follower is slow or down, writes stall.

**Semi-synchronous** is the common compromise: one follower is synchronous and the rest are asynchronous. If the synchronous follower fails, another is promoted to take its place. PostgreSQL's `synchronous_standby_names` with `ANY 1 (...)` and MySQL's semi-sync replication both work this way.

For a ledger, losing an acknowledged write means telling a customer their payment succeeded and then having no record of it. Most financial systems run at least one synchronous replica for the core write path, usually in a different availability zone, and accept the extra millisecond or two of write latency.

## 3. Failover: Where Things Go Wrong

When the leader fails, a follower must be promoted. This sounds simple. It's one of the riskiest operations in a database system.

**Detecting failure.** There's no reliable way to distinguish a dead leader from a slow one or an unreachable one. Failover systems use timeouts, and every timeout is a trade-off: too short causes unnecessary failovers during brief hiccups; too long means minutes of unavailability.

**Choosing the new leader.** Ideally the follower with the most recent data. With asynchronous replication, even the most up-to-date follower may be missing the last few writes.

**Lost writes.** Writes the old leader acknowledged but never replicated are gone. Worse, if the old leader comes back, it may hold writes that conflict with what the new leader accepted since. These usually have to be discarded. If other systems already acted on them, such as a payment notification sent to a merchant, you now have external effects for writes that no longer exist in your database.

**Split brain.** If the old leader is only partitioned, not dead, it may keep accepting writes while the new leader also accepts writes. Two leaders, diverging histories. Preventing this requires **fencing**: making sure the old leader can no longer write, by revoking its access to storage, or by having every write carry a leadership term number that storage rejects if it's out of date.

This is exactly the problem consensus protocols solve. In the [Raft post](/2023/raft-consensus-protocol/), we saw how terms and majority votes guarantee at most one leader per term and ensure a new leader has every committed entry. Many modern databases use Raft or Paxos internally for exactly this reason, and many failover managers for traditional databases use a consensus store like etcd or ZooKeeper to decide who the leader is.

## 4. Replication Lag and the Anomalies It Causes

With asynchronous followers, there's always some lag between a write on the leader and its appearance on followers. Usually it's milliseconds. Under heavy load, during large transactions, or when a follower is recovering, it can reach seconds or minutes.

When reads go to followers, lag shows up as anomalies. There are three classic ones.

### Read-your-writes

A user writes something, then reads it back from a replica that hasn't caught up. Their own change appears to be missing. This is the deposit example from the introduction.

Fixes:

- **Read from the leader for data the user recently changed.** For example, route a customer's reads to the leader for a few seconds after they make a write.
- **Track replication position.** After a write, record the leader's log position (Postgres LSN, MySQL GTID). Route reads only to replicas that have replayed at least that position, or wait until one has.
- **Read your own account from the leader, other data from replicas.** A customer's own balance is worth a leader read; a list of supported currencies isn't.

A simple time-window approach in Go:

```go
type ReadRouter struct {
    primary   *sql.DB
    replica   *sql.DB
    window    time.Duration
    mu        sync.Mutex
    lastWrite map[string]time.Time // customer ID → last write time
}

func (r *ReadRouter) MarkWrite(customerID string) {
    r.mu.Lock()
    r.lastWrite[customerID] = time.Now()
    r.mu.Unlock()
}

func (r *ReadRouter) DBFor(customerID string) *sql.DB {
    r.mu.Lock()
    t, ok := r.lastWrite[customerID]
    r.mu.Unlock()

    if ok && time.Since(t) < r.window {
        return r.primary
    }
    return r.replica
}
```

This only works when a customer's requests all hit the same instance, or when the last-write time travels with the request, for example in a session cookie or token. With many instances behind a load balancer, carrying a "last write position" in the session is the more robust approach.

### Monotonic reads

A user reads from a replica that's caught up, then from one that's behind, and sees data go **backwards in time**. A transaction appears, then disappears.

Fix: route each user consistently to the same replica, for example by hashing their user ID. If that replica fails, they'll be rerouted, but in normal operation they won't jump between replicas with different lag.

### Consistent prefix reads

Two causally related writes appear in the wrong order. A customer sees "transfer completed" before "transfer initiated," or sees a trade's fill without the order that caused it.

This mostly affects partitioned systems, where different partitions replicate independently. Within a single leader-follower database, followers apply changes in order, so a single replica can't show writes out of order.

### Don't forget the application

Replica lag also affects code, not just users. A background job that writes a row on the leader and then immediately reads it from a replica might not find it. A common symptom is intermittent "not found" errors right after a create. The fix is the same: read from the leader within the same workflow, or pass the data along instead of re-reading it.

## 5. Multi-Leader Replication

In multi-leader (or active-active) replication, more than one node accepts writes. Each leader replicates its changes to the others.

The main motivation is multi-region deployments: users in each region write to a local leader, with low latency, and the system keeps working if a region is cut off.

The cost is **write conflicts**. If two leaders accept conflicting changes to the same record at the same time, the system has to resolve them somehow:

- **Last write wins (LWW):** keep the write with the latest timestamp. Simple, and silently discards data. It also depends on clocks, which we'll see later are less trustworthy than they look.
- **Merge:** combine both changes, which works for some data types (sets, counters) through techniques like CRDTs.
- **Application-defined resolution:** store both versions and let the application or a human decide.

Now imagine an account with a $100 balance, and a $100 withdrawal accepted by each of two leaders at the same moment. Both checks pass locally. After replication, the customer has withdrawn $200 from a $100 account, and no conflict resolution rule fixes that after the fact. The money is gone.

This is why balances, ledgers and anything with invariants generally avoid multi-leader writes. Common alternatives:

- **Home region per account:** each customer's data has one leader, in one region. Writes for that customer always go there. Other regions forward writes or serve reads only.
- **Consensus-based databases** (Spanner, CockroachDB) that replicate writes synchronously across regions with a single logical leader per range of data, trading write latency for correctness.

Multi-leader works well for data where conflicts are rare or harmless: user preferences, collaborative documents with merge logic, caches.

## 6. Leaderless Replication

Leaderless systems, popularized by Amazon's Dynamo paper and used by Cassandra and ScyllaDB, have no leader at all. The client, or a coordinator node, sends each write to several replicas, and reads from several replicas too.

With `N` replicas, a write succeeds when `W` replicas acknowledge it, and a read queries `R` replicas. If `R + W > N`, every read overlaps with at least one replica that has the latest write.

```text
N = 3, W = 2, R = 2

write → [A ✓] [B ✓] [C ✗ (down)]     succeeds with 2 acks
read  → [B: v2] [C: v1]              returns v2 (newest), repairs C
```

Leaderless replication is highly available: there's no failover, because there's no leader to fail. Nodes that missed writes are repaired by **read repair** (fixing stale replicas found during reads) and **anti-entropy** processes that compare replicas in the background.

But quorums are subtler than they look, and concurrent writes still produce conflicts that need resolution. We'll cover quorums properly in a later post. For now, it's enough to know leaderless systems favour availability and write throughput, and are rarely the right place for data with strict invariants.

## 7. Choosing a Model

| | Leader-follower | Multi-leader | Leaderless |
|---|---|---|---|
| Write conflicts | None | Yes, must resolve | Yes, must resolve |
| Write availability during leader failure | Interrupted during failover | Continues in other leaders | Continues |
| Multi-region writes | Slow (single leader) | Fast (local leader) | Fast |
| Consistency | Strong on leader, lag on replicas | Eventual | Tunable |
| Typical use | Most transactional databases | Multi-region apps with mergeable data | High-volume, high-availability stores |

For most systems that handle money, the answer is leader-follower with at least one synchronous replica, a consensus-backed failover process, and careful routing of reads that need to be fresh. Multi-leader and leaderless replication have their place, usually around the core, not in it.

## Conclusion

Replication is how databases survive failures and scale reads, but every model makes trade-offs:

- **Asynchronous replication** is fast and can lose acknowledged writes on failover.
- **Synchronous replication** protects writes at the cost of latency and availability.
- **Failover** is a distributed systems problem: detecting failure, choosing a leader and preventing split brain.
- **Replica lag** causes anomalies users notice: their own writes missing, data going backwards, effects before causes.
- **Multi-leader and leaderless** replication give availability and local writes, at the cost of conflicts that can't preserve invariants like "never overdraw."

The practical skill is matching each read and write to the guarantees it actually needs.

### What's next?

In Part 10, we'll look at what happens when one leader can't handle all the writes:

**Partitioning and Sharding**

We'll compare range and hash partitioning, look at how to choose a shard key, and see why hot spots, rebalancing and cross-shard transactions make sharding a decision to take carefully.

---

*Further reading:*

- [Designing Data-Intensive Applications, Chapter 5: Replication](https://dataintensive.net/)
- [PostgreSQL Documentation: Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)
- [Amazon: Dynamo, Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [GitHub Engineering: October 21 Post-Incident Analysis](https://github.blog/2018-10-30-oct21-post-incident-analysis/)
