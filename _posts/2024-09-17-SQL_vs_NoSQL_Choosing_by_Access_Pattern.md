---
title: "SQL vs NoSQL: Choosing by Access Pattern"
date: 2024-09-17T21:05:00-04:00
slug: sql-vs-nosql-choosing-by-access-pattern
excerpt: "Relational, document, key-value and wide-column stores compared by what actually matters: data model, transactions, query flexibility and how they scale. Modelling the same account ledger in Postgres and in DynamoDB shows why access patterns, not hype, should decide."
categories:
  - system-design
tags:
  - system-design
  - databases
  - postgres
  - architecture
series: system-design-fundamentals
series_part: 8
---

{% include series.html %}

"Should we use SQL or NoSQL?" is usually the wrong question.

It treats a broad family of very different databases as one choice, and it tends to get answered by fashion: relational databases are "old and don't scale," NoSQL is "fast and flexible." Neither claim holds up. Plenty of very large companies run their core financial systems on relational databases. Plenty of NoSQL deployments struggle because the data didn't fit the model.

A better question is: **what are the access patterns, and which data model and consistency guarantees fit them?**

In this post we'll look at the main database families, compare them on the dimensions that matter, and then model the same problem, an account with a balance and a transaction history, in both a relational database and a key-value store.

## 1. The Database Families

"NoSQL" is a label for what something isn't. It's more useful to talk about data models:

| Model | Examples | Shape of data | Good at |
|---|---|---|---|
| Relational | PostgreSQL, MySQL | Tables, rows, foreign keys | Transactions, joins, ad hoc queries |
| Document | MongoDB, Couchbase | Nested JSON-like documents | Self-contained aggregates read as a unit |
| Key-value | DynamoDB, Redis, etcd | Values looked up by key | Very fast lookups at massive scale |
| Wide-column | Cassandra, ScyllaDB, Bigtable | Rows partitioned by key, sorted columns | High write volume, time-ordered data |
| Graph | Neo4j, Neptune | Nodes and edges | Relationship traversal |

There's also a category often called **NewSQL** or distributed SQL: Spanner, CockroachDB, YugabyteDB. These offer a relational model and transactions on top of automatic partitioning and replication. They blur the old distinction considerably.

## 2. Data Model: How Data Is Shaped and Related

**Relational databases** store data in normalized tables. Relationships are expressed with foreign keys and assembled at query time with joins. The same data can serve many different queries, including ones nobody anticipated when the schema was designed.

**Document databases** store an entire aggregate, say an order with its line items and shipping address, as one document. Reading the whole aggregate is a single fetch. Relationships *between* aggregates are weaker: joins are limited or done in application code.

**Key-value and wide-column stores** are designed around the key. You get extremely fast, predictable access when you know the key, and very little help when you don't. You design the schema around the queries, often denormalizing the same data into several shapes.

This is the most important difference. In a relational database, **you model the data and then write queries**. In most NoSQL stores, **you model the queries and then shape the data to fit them.**

That makes NoSQL schemas very efficient for known access patterns, and painful when requirements change. Adding a new query to a relational schema is usually a new index. Adding one to a DynamoDB table might mean a new secondary index, a backfill, or a redesign.

## 3. Transactions and Consistency

For financial systems, this dimension often decides everything.

**Relational databases** provide multi-row, multi-table ACID transactions as a core feature. Moving money between two accounts, inserting a ledger entry and updating a balance can all happen atomically, with constraints enforced by the database.

**NoSQL stores** historically offered atomicity only for a single key or document. That has changed: MongoDB supports multi-document transactions, and DynamoDB offers transactional writes across up to 100 items. But these features usually come with limits on size, throughput and latency, and the surrounding ecosystem is built around single-item operations.

Consistency also varies:

- Many NoSQL systems default to **eventual consistency** for reads from replicas, with strongly consistent reads available at higher cost or latency.
- Cassandra-style systems offer **tunable consistency**: you choose how many replicas must acknowledge each read and write.
- Relational databases give strong consistency on the primary, and replication lag on read replicas.

We'll cover consistency models in detail later in this series. For now, the key question is: **does any of your data need invariants that span multiple records?** "The sum of all ledger entries equals the balance." "An order can't be filled for more shares than the customer holds." If yes, you want transactions that cover those records.

## 4. Scaling

The common claim is that relational databases scale vertically and NoSQL scales horizontally. There's some truth to it, but it's incomplete.

A single modern relational database server can handle tens of thousands of transactions per second and many terabytes of data. As we saw in the estimation post, many systems that "need NoSQL for scale" are actually two orders of magnitude below that ceiling. And relational databases scale reads with replicas easily.

What NoSQL stores do well is **built-in partitioning**. DynamoDB and Cassandra spread data across many nodes automatically, by partition key, with no application-level sharding. Capacity grows by adding nodes. For workloads that genuinely outgrow one machine's write capacity, that matters a lot.

The catch is that this scaling only works if your access patterns align with the partition key. Queries that span partitions, like "all transactions over $10,000 across all accounts today," are expensive or impossible without a separate index or a different system.

| | Relational | Key-value / wide-column |
|---|---|---|
| Read scaling | Replicas, caching | Built in |
| Write scaling | Vertical, then manual sharding | Built in, by partition key |
| Cross-partition queries | Natural on one node | Expensive or unsupported |
| Operational model | Fewer, larger nodes | Many nodes, or fully managed |

## 5. Modelling an Account Ledger in Postgres

Requirements:

- Look up an account's current balance.
- List an account's transactions, newest first.
- Post a debit only if the balance is sufficient.
- Never let a single external payment be recorded twice.

In Postgres:

```sql
CREATE TABLE accounts (
    id       BIGINT PRIMARY KEY,
    currency CHAR(3) NOT NULL,
    balance  BIGINT NOT NULL CHECK (balance >= 0)
);

CREATE TABLE ledger_entries (
    id           BIGSERIAL PRIMARY KEY,
    account_id   BIGINT NOT NULL REFERENCES accounts(id),
    amount       BIGINT NOT NULL,     -- negative for debits
    external_ref TEXT NOT NULL UNIQUE,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX ON ledger_entries (account_id, created_at DESC);
```

Posting a debit:

```sql
BEGIN;

INSERT INTO ledger_entries (account_id, amount, external_ref)
VALUES (42, -2500, 'pay_8f3k2');

UPDATE accounts
   SET balance = balance - 2500
 WHERE id = 42;

COMMIT;
```

The database does a lot of the work for us:

- The `CHECK (balance >= 0)` constraint rejects an overdraft; the transaction rolls back.
- The `UNIQUE` constraint on `external_ref` rejects a duplicate payment.
- The transaction guarantees that the ledger entry and the balance update both happen or neither does.
- The row lock taken by the `UPDATE` serializes concurrent debits on the same account, so two simultaneous withdrawals can't both spend the same money.

And new queries are easy. Finance wants "total debits by currency per day"? That's a `GROUP BY`, maybe an index. No redesign.

## 6. Modelling the Same Ledger in DynamoDB

In DynamoDB, we design around access patterns. A common approach is a single table where the account and its entries share a partition key:

```text
PK              SK                          Attributes
--------------  --------------------------  -------------------------
ACCOUNT#42      META                        balance=10000, currency=CAD
ACCOUNT#42      TX#2024-09-17T14:02:11Z#a1  amount=-2500, ref=pay_8f3k2
ACCOUNT#42      TX#2024-09-16T09:15:40Z#b7  amount=+5000, ref=dep_19x
REF#pay_8f3k2   REF                         account=42
```

- **Current balance:** get item `(ACCOUNT#42, META)`.
- **Recent transactions:** query `PK = ACCOUNT#42` and `SK begins_with TX#`, in descending order.
- **Duplicate protection:** a separate item keyed by the external reference, written only if it doesn't already exist.

Posting a debit uses a transactional write with conditions:

```text
TransactWriteItems:
  1. Put    (REF#pay_8f3k2, REF)
            Condition: attribute_not_exists(PK)
  2. Update (ACCOUNT#42, META)
            SET balance = balance - 2500
            Condition: balance >= 2500
  3. Put    (ACCOUNT#42, TX#2024-09-17T14:02:11Z#a1)
```

All three succeed or none do. It works, and it scales horizontally with no sharding work on our side.

But notice what changed:

- **We hand-built the constraints** that Postgres gave us declaratively. Every code path that writes must remember them.
- **The schema encodes the queries.** "Total debits by currency per day across all accounts" doesn't fit this layout at all. We'd need a secondary index, a stream into an analytics store, or both.
- **Transactions have limits** on item count and size, and cost more than single-item writes.
- **Hot accounts** are a risk. A merchant account receiving thousands of payments per second concentrates writes on one partition key, and each partition has throughput limits.

Neither model is wrong. They make different things easy.

## 7. Choosing by Access Pattern

Here's the framework I use:

**Start with relational by default** when:

- Data is interrelated and you need invariants across records.
- Access patterns aren't fully known yet, or will evolve.
- Analysts and operations teams need ad hoc queries.
- Peak write volume fits comfortably on one primary, or on a modest number of shards.

This describes most core financial data: accounts, ledgers, orders, payments.

**Choose a key-value or wide-column store** when:

- Access is almost always by a known key.
- The access patterns are well understood and stable.
- Scale or availability needs exceed what a single primary can provide.
- Cross-record invariants are rare or can be enforced within a single partition.

Good fits: idempotency key storage, session state, feature flags, rate limiter counters, high-volume event and audit logs, per-user activity feeds.

**Choose a document store** when your data naturally forms self-contained aggregates that are read and written as a unit and rarely joined, such as product catalogues or user profiles with flexible attributes.

**Consider distributed SQL** when you need relational semantics and transactions, but at a scale or availability level (multi-region writes, for example) that a single primary can't provide, and you can accept higher write latency and operational complexity.

## 8. Most Systems Use More Than One

Large systems rarely pick one database. A typical brokerage or payments platform might have:

```text
Postgres          - accounts, orders, ledger (source of truth)
Redis             - rate limits, short-lived idempotency cache, sessions
Kafka             - event stream between services
Cassandra/Dynamo  - high-volume activity history, audit trails
Data warehouse    - analytics, reporting, reconciliation
Search index      - transaction search for support teams
```

This is often called polyglot persistence. The important discipline is to have **one source of truth for each piece of data**, with the other stores derived from it, ideally via change data capture or events, rather than having the application write to several stores and hope they agree.

## Conclusion

SQL vs NoSQL is a false binary. The real decision is about:

- **Data model:** do you model data and query flexibly, or model queries and shape data to match?
- **Transactions:** do your invariants span multiple records?
- **Scale:** does your write volume truly exceed a single primary, and do your queries align with a partition key?
- **Change:** how well do you understand your access patterns today, and how much will they change?

For core financial data, the answers usually point to a relational database, partitioned when necessary. For high-volume, key-based access patterns around the edges, NoSQL stores are often the better tool. Most systems need both, with clear ownership of which one is the truth.

### What's next?

In Part 9, we'll look at how databases keep copies of data in sync:

**Replication: Leader-Follower, Multi-Leader and Leaderless**

We'll see how each replication model handles writes and failover, what replication lag does to users, and the anomalies that show up when reads go to replicas.

---

*Further reading:*

- [Designing Data-Intensive Applications, Chapter 2: Data Models and Query Languages](https://dataintensive.net/)
- [Amazon DynamoDB Developer Guide: Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)
- [Alex DeBrie: The What, Why, and When of Single-Table Design with DynamoDB](https://www.alexdebrie.com/posts/dynamodb-single-table/)
- [PostgreSQL Documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
