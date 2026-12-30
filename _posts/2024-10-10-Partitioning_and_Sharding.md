---
title: "Partitioning and Sharding"
date: 2024-10-10T21:30:00-04:00
slug: partitioning-and-sharding
excerpt: "Range vs hash partitioning, how to choose a shard key for a payments or brokerage workload, hot partitions from very large merchants, local vs global secondary indexes, rebalancing with logical shards, and why cross-shard transfers are the real cost of sharding."
categories:
  - system-design
tags:
  - system-design
  - databases
  - sharding
  - scalability
series: system-design-fundamentals
series_part: 10
---

{% include series.html %}

Replication gives you copies of the same data. Eventually, that's not enough.

Read replicas can absorb read traffic, but every write still goes to one leader. When that leader runs out of write throughput, storage or memory for its working set, adding more replicas doesn't help. You need to split the data itself so that different machines own different parts of it.

That's **partitioning**, usually called **sharding** when the partitions live on separate database servers.

Sharding is one of the most powerful scaling techniques there is. It's also one of the hardest to undo. Pick the wrong shard key and you'll live with hot spots and cross-shard queries for years. In this post we'll look at the partitioning strategies, how to choose a key, and the costs that come with splitting data.

## 1. When You Actually Need to Shard

Sharding adds real complexity to every part of the system: queries, transactions, schema changes, backups, operations. Before doing it, exhaust the simpler options:

- **Scale up.** Modern database servers have hundreds of cores and terabytes of memory. As we saw in the [scaling post](/2023/vertical-vs-horizontal-scaling/), vertical scaling buys more time than people expect.
- **Add read replicas and caching** if the pressure is mostly reads.
- **Archive cold data.** A transactions table with seven years of history, where 99% of queries touch the last 90 days, can move old rows to cheaper storage.
- **Split by function.** Move unrelated data, like notifications, audit logs or analytics, into separate databases. This is sometimes called vertical partitioning, and it often buys years.
- **Optimize the expensive queries.** Bad indexes can make a database look overloaded when it isn't.

When writes or data volume still outgrow one primary, it's time to shard.

## 2. Range Partitioning

Range partitioning assigns contiguous ranges of a key to each partition:

```text
Partition 1: account_id      1 – 1,000,000
Partition 2: account_id 1,000,001 – 2,000,000
Partition 3: account_id 2,000,001 – 3,000,000
```

Or by time:

```text
transactions_2024_08
transactions_2024_09
transactions_2024_10
```

**Strengths:**

- Range queries are efficient. "All transactions from September" touches one partition.
- Easy to understand and to reason about.
- Time-based partitions make archival simple: drop or detach the oldest partition.

**Weaknesses:**

- **Hot spots** when access concentrates on one range. With time-based partitioning, all new writes go to the current partition. With sequential IDs, new accounts all land on the last partition.

Range partitioning by time is excellent **within** a single database, for example Postgres declarative partitioning of a large transactions table, mainly for archival and query pruning. As the basis for distributing writes across servers, it usually creates a hot spot.

## 3. Hash Partitioning

Hash partitioning applies a hash function to the key and uses the result to pick a partition:

```text
partition = hash(account_id) mod number_of_partitions
```

A good hash spreads keys evenly, regardless of how the keys themselves are distributed. Sequential IDs, new accounts and popular ranges all scatter across partitions.

**Strengths:**

- Even distribution of data and load, for most workloads.
- No hot spot from sequential keys or time.

**Weaknesses:**

- Range queries across keys touch every partition.
- `mod N` partitioning is painful to change, as we'll see in the rebalancing section.

Most sharded OLTP systems use some form of hash partitioning on the shard key.

## 4. Choosing a Shard Key

The shard key is the most important decision in a sharded design. A good shard key:

1. **Appears in almost every query**, so most queries go to a single shard.
2. **Groups data that is accessed or updated together**, so transactions stay within one shard.
3. **Has high cardinality and spreads load evenly**, so no shard is much hotter than the others.

These goals often conflict. Let's look at two examples.

### A payments platform

Most queries in a merchant-facing payments API are scoped to one merchant: list my charges, get this refund, show today's payouts. Sharding by `merchant_id` means:

- Nearly every API request hits one shard.
- A merchant's charges, refunds and balances can be updated in one local transaction.
- Merchant-level reporting stays on one shard.

The weakness is uneven merchant size. A handful of very large merchants can generate more traffic than thousands of small ones combined. Their shard becomes hot. We'll come back to this.

### A brokerage

For a brokerage, most activity is per customer account: positions, orders, cash balance, statements. Sharding by `account_id` keeps each customer's data together, so placing an order can check buying power, reserve cash and record the order in one transaction.

But some data doesn't fit the key. Market data, instrument reference data and exchange connectivity are global. These usually live outside the sharded store entirely, replicated to every shard or served by separate systems.

### Keys to avoid

- **Timestamps** concentrate all current writes on one shard.
- **Low-cardinality fields** like country or currency create a few huge shards.
- **Keys that change.** If a record's shard key can change, moving it between shards becomes a distributed operation.

## 5. Hot Partitions

Even with a good hash, a single key can be hot. Hashing spreads keys across shards; it can't split one key across shards.

For the payments platform, one large merchant during a flash sale might receive thousands of charges per second, all hitting the same shard and, worse, often the same rows.

Options, from simplest to most involved:

- **Isolate large tenants.** Give the biggest merchants dedicated shards. A directory (see below) makes this straightforward.
- **Split the hot key.** Append a suffix to spread one logical key across several partitions (`merchant_123#0` to `merchant_123#7`). Writes scatter; reads that need the whole merchant gather from all sub-keys.
- **Avoid hot rows.** A single `balance` row updated on every charge serializes all writes for that merchant. Recording individual ledger entries and computing or periodically rolling up the balance spreads the contention. Some systems keep several balance "buckets" per account and sum them.

Hot partitions are usually discovered in production, during the busiest hour of the year. It's worth asking upfront: **what is the largest single key we'll ever have, and what happens when it spikes 10x?**

## 6. Secondary Indexes

Queries by the shard key route to one shard. Queries by anything else are harder.

Suppose we shard charges by `merchant_id` and a support engineer needs to find a charge by its `id` or by the customer's email. There are two approaches.

**Local (document-partitioned) indexes.** Each shard indexes only its own data. To query by email, you ask every shard and combine the results, which is called scatter-gather. Writes are cheap; these reads are expensive and their latency is set by the slowest shard.

**Global (term-partitioned) indexes.** A separate index, itself partitioned by the indexed value, maps email to the shards that contain matching rows. Reads hit one index partition, then the right shard. Writes now update two places, usually asynchronously, so the global index can lag behind.

A common trick avoids the problem for IDs: **encode the shard in the ID.** If charge IDs embed the merchant's shard number, any charge can be routed directly from its ID without an index lookup.

```text
ch_ 0417 _ 9f8a2b3c
    ^^^^
    logical shard
```

For everything else, such as search by email, card fingerprint or amount, the usual answer is a separate search or analytics system fed by change data capture, not the OLTP shards.

## 7. Routing and Rebalancing

The application needs to know which shard holds a key, and that mapping has to change as you add capacity.

### The problem with mod N

`hash(key) mod N` is simple until N changes. Going from 4 shards to 5 changes the shard for roughly 80% of keys. Every one of them has to move, all at once.

### Logical shards

A much better approach is to use many more **logical shards** than physical servers, fixed for the lifetime of the system, and map logical shards to physical servers through a small directory:

```go
const LogicalShards = 4096

type ShardMap struct {
    mu       sync.RWMutex
    physical [LogicalShards]string // logical shard → database DSN
}

func LogicalShard(merchantID string) int {
    h := fnv.New64a()
    h.Write([]byte(merchantID))
    return int(h.Sum64() % LogicalShards)
}

func (m *ShardMap) DSNFor(merchantID string) string {
    shard := LogicalShard(merchantID)

    m.mu.RLock()
    defer m.mu.RUnlock()
    return m.physical[shard]
}

// Move reassigns one logical shard to a different physical database,
// after its data has been copied there.
func (m *ShardMap) Move(shard int, dsn string) {
    m.mu.Lock()
    defer m.mu.Unlock()
    m.physical[shard] = dsn
}
```

The key-to-logical-shard mapping never changes. Adding capacity means moving some logical shards to a new server. You move whole logical shards one at a time, each a small fraction of the data, rather than reshuffling everything.

In practice the shard map lives in a strongly consistent store (etcd, ZooKeeper, or a small replicated database) and is cached by every service instance with a version number, so instances can detect when their copy is stale.

### Directory-based routing

For multi-tenant systems, an explicit directory mapping each tenant to a shard gives the most control. You can place large merchants on dedicated hardware, move a single tenant, and keep related tenants together. The cost is an extra lookup, almost always cached, and one more critical component to run.

### Moving data online

Moving a logical shard without downtime generally follows the same steps:

1. Copy existing data to the new server.
2. Stream ongoing changes (via replication or change data capture) until the copy is caught up.
3. Briefly pause writes for that logical shard, verify the copy is fully caught up.
4. Update the shard map so writes go to the new server.
5. Resume writes, then clean up the old copy.

Step 3 is usually a pause of milliseconds to seconds for one logical shard, which is why small logical shards are so valuable.

## 8. The Real Cost: Cross-Shard Operations

The hardest part of sharding isn't routing. It's operations that span shards.

### Cross-shard queries

Reports and admin queries that need data from every shard become scatter-gather operations, or move to a separate analytics store. Plan for this upfront; don't discover it when finance asks for month-end totals.

### Cross-shard transactions

Consider a transfer between two brokerage accounts on different shards: debit account A, credit account B. On one database, that's a single transaction. Across shards, it's a distributed transaction.

Options:

- **Two-phase commit** gives atomicity across shards, at the cost of latency, blocking during coordinator failure and operational complexity, as we covered in the [2PC post](/2023/two-phase-commit/).
- **Sagas** break the operation into local steps with compensating actions: debit A, then credit B, and if crediting B fails, refund A. The system passes through intermediate states that must be acceptable to the business.
- **An intermediate ledger account** with a durable transfer record: debit A into a "transfers in flight" account, then move from there into B. Each step is a local transaction, and the in-flight balance is always visible and reconcilable.

The best option is often to **design the shard key so that most operations never cross shards**. If 99% of money movement is within one merchant or one customer account, cross-shard transfers can use a slower, more careful path without hurting the common case.

## Conclusion

Sharding is how databases scale writes and data beyond a single machine, but it's a long-term commitment:

- **Delay it** with vertical scaling, replicas, archiving and functional splits.
- **Hash partitioning** spreads load evenly; **range partitioning** suits time-based data within a database.
- **The shard key** should appear in most queries, keep related data together and spread load evenly.
- **Hot keys** need explicit handling: tenant isolation, key splitting, avoiding hot rows.
- **Logical shards** mapped to physical servers make rebalancing incremental instead of disruptive.
- **Cross-shard transactions** are the true cost; design the key so they're rare.

Choose the shard key as carefully as you'd choose an API. Changing it later means migrating all of your data.

### What's next?

In Part 11, we'll look more closely at one technique for mapping keys to nodes:

**Consistent Hashing Explained**

We'll build the hash ring, see why virtual nodes matter, and look at where consistent hashing is used in caches, databases and load balancers.

---

*Further reading:*

- [Designing Data-Intensive Applications, Chapter 6: Partitioning](https://dataintensive.net/)
- [PostgreSQL Documentation: Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Figma: How Figma's Databases Team Lived to Tell the Scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)
- [Notion: Herding Elephants, Lessons Learned from Sharding Postgres at Notion](https://www.notion.com/blog/sharding-postgres-at-notion)
