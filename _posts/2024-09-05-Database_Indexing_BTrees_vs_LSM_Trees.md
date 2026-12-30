---
title: "Database Indexing: B-Trees vs LSM-Trees"
date: 2024-09-05T20:20:00-04:00
slug: database-indexing-b-trees-vs-lsm-trees
excerpt: "How B-tree and LSM-tree storage engines lay out data, why one favours reads and the other writes, what write and read amplification cost you, and how to design composite and covering indexes for a transactions table without killing write throughput."
categories:
  - system-design
tags:
  - system-design
  - databases
  - postgres
  - performance
series: system-design-fundamentals
series_part: 7
---

{% include series.html %}

Most performance problems in backend systems end in the database, and most database performance problems come down to indexes.

A query that scans 40 million rows to find one customer's last 20 transactions takes seconds. The same query with the right index takes a millisecond. Add too many indexes, though, and every insert slows down, because each index has to be updated on every write.

To make good indexing decisions, it helps to understand what an index actually is on disk. In this post we'll look at the two dominant storage engine designs, B-trees and log-structured merge trees (LSM-trees), the trade-offs between them, and practical index design for a typical financial workload.

## 1. Why Indexes Exist

Without an index, finding rows that match a condition means reading every row: a **full table scan**. Its cost grows linearly with the table.

An index is a separate data structure, sorted by one or more columns, that lets the database find matching rows without scanning everything. It is the same idea as the index at the back of a book: look up the term, get a page number.

Indexes are not free:

- **Every write updates every index on the table.** A table with eight indexes does nine writes for every insert.
- **Indexes take space,** sometimes more than the table itself.
- **The optimizer has to choose** between them, and occasionally chooses badly.

So the question is always which indexes earn their cost.

## 2. B-Trees: Sorted Pages, Updated in Place

The B-tree (more precisely the B+tree) has been the default index structure in relational databases for decades. PostgreSQL, MySQL's InnoDB, SQL Server and Oracle all use it.

A B-tree organizes keys into fixed-size **pages**, typically 8 KB or 16 KB, arranged in a balanced tree:

```text
                      [ 100 | 500 ]                  root
                     /      |      \
          [ 20 | 60 ]   [ 200 | 350 ]   [ 700 | 900 ]   internal
          /   |   \       /   |   \        /   |   \
      [leaf][leaf][leaf] [leaf][leaf][leaf] [leaf][leaf][leaf]
       → rows / row pointers, linked left to right →
```

Each internal page holds hundreds of keys, so the tree is very shallow. A B-tree with a branching factor of 500 and four levels can address over 60 billion entries. Finding any key takes about four page reads, and the top levels are almost always cached in memory, so in practice it's often one or two disk reads.

Leaf pages are linked to each other, which makes **range scans** efficient: find the first key, then walk the leaves in order.

Writes update pages **in place**. To insert a key, the database finds the right leaf and adds the key. If the page is full, it splits into two and the parent gets a new pointer. To stay durable through crashes, every change is first written to a write-ahead log (WAL), then applied to the page.

**B-tree strengths:**

- Predictable, fast point lookups and range scans.
- Each key exists in exactly one place, which makes transactional locking straightforward.
- Mature, well-understood behaviour.

**B-tree weaknesses:**

- Random writes. Inserting keys in random order (like random UUIDs) touches pages all over the tree, causing page splits and poor cache usage.
- Write amplification. Changing a few bytes rewrites an entire page, plus the WAL record.
- Fragmentation over time as pages split and empty out.

## 3. LSM-Trees: Append, Then Merge

Log-structured merge trees take the opposite approach: **never update in place.** They are used by RocksDB, Cassandra, ScyllaDB, LevelDB, and as the storage engine under systems like CockroachDB and TiKV.

The write path:

1. Append the write to a WAL for durability.
2. Insert it into an in-memory sorted structure, the **memtable**.
3. When the memtable fills, flush it to disk as an immutable sorted file, an **SSTable** (sorted string table).
4. In the background, **compact** SSTables: merge several files into fewer, larger ones, discarding overwritten and deleted values.

```text
 writes
   |
   v
[ memtable ]  (in memory, sorted)
   |  flush
   v
[SST][SST][SST]        level 0  (recent, may overlap)
   |  compaction
   v
[   SST   ][   SST   ]      level 1
   |  compaction
   v
[      SST      ][      SST      ]   level 2 ...
```

All disk writes are sequential, large and append-only. That makes LSM-trees excellent at sustaining high write throughput, especially on hardware where sequential I/O is much cheaper than random I/O.

Reads are more involved. A key might be in the memtable or in any SSTable, so a read may have to check several files, newest first. Two techniques keep this fast:

- **Bloom filters** per SSTable answer "is this key definitely not in this file?" cheaply, so most files are skipped without a disk read.
- **Compaction** keeps the number of files a read has to check small.

**LSM strengths:**

- Very high write throughput.
- Good compression, since SSTables are immutable and written in bulk.
- Handles random-key inserts well, since everything is sorted in memory first.

**LSM weaknesses:**

- Reads can touch multiple files; range scans have to merge across levels.
- Compaction consumes disk I/O and CPU in the background, and can cause latency spikes if it falls behind.
- Deletes are writes (tombstones) that only reclaim space after compaction.

## 4. The Amplification Trade-off

Storage engines are often compared with three kinds of amplification:

- **Write amplification:** bytes written to disk per byte of data written by the application.
- **Read amplification:** disk reads per logical read.
- **Space amplification:** bytes on disk per byte of live data.

You can't minimize all three at once.

| | B-tree | LSM-tree |
|---|---|---|
| Write amplification | Moderate to high (whole pages rewritten) | Varies with compaction strategy; data rewritten at each level |
| Read amplification | Low (one path down the tree) | Higher (multiple levels), reduced by Bloom filters |
| Space amplification | Fragmentation, empty space in pages | Obsolete versions until compacted |
| Write pattern | Random, in place | Sequential, append-only |
| Latency consistency | Steady | Can spike during heavy compaction |

Rough guidance:

- **Read-heavy, transactional workloads with range queries:** B-trees are the default for good reason.
- **Write-heavy workloads**, such as event logs, time series and audit trails, with simpler read patterns: LSM-trees shine.

Most application engineers don't pick a storage engine directly. They pick a database. But knowing what's underneath explains behaviour you'll see in production: why bulk loads with random UUIDs are slow in Postgres, or why a Cassandra cluster's read latency jumps when compaction falls behind.

## 5. Designing Indexes: A Transactions Table

Let's make this concrete with a table every fintech has in some form:

```sql
CREATE TABLE transactions (
    id           BIGINT PRIMARY KEY,
    account_id   BIGINT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL,
    amount       BIGINT NOT NULL,        -- minor units
    currency     CHAR(3) NOT NULL,
    status       TEXT NOT NULL,          -- pending, posted, reversed
    external_ref TEXT,
    description  TEXT
);
```

The most common query is "show this account's recent transactions":

```sql
SELECT id, created_at, amount, currency, status, description
FROM transactions
WHERE account_id = $1
ORDER BY created_at DESC
LIMIT 50;
```

### Composite indexes and column order

An index on `account_id` alone finds the account's rows but then has to sort them by `created_at`. An index on `(account_id, created_at)` stores the rows already sorted within each account:

```sql
CREATE INDEX idx_tx_account_created
    ON transactions (account_id, created_at DESC);
```

Now the database jumps to the account's section of the index and reads the first 50 entries. No sort, no scan.

**Column order matters.** A composite index on `(a, b)` works like a phone book sorted by last name, then first name. It helps queries filtering on `a`, or on `a` and `b`. It does not help queries filtering only on `b`. A useful rule of thumb is: equality columns first, then range or sort columns.

### Covering indexes

Even with the right index, the database still has to fetch each matching row from the table (the "heap" in Postgres) to read `amount`, `status` and the rest. If the index **includes** those columns, it can answer the query from the index alone:

```sql
CREATE INDEX idx_tx_account_created_covering
    ON transactions (account_id, created_at DESC)
    INCLUDE (amount, currency, status);
```

This is called an **index-only scan**. It's a big win for hot queries, at the cost of a larger index. In Postgres it also depends on the visibility map being up to date, which is one more reason vacuum matters.

### Partial indexes

Suppose an operations dashboard frequently queries transactions stuck in `pending`, which is a tiny fraction of the table:

```sql
CREATE INDEX idx_tx_pending
    ON transactions (created_at)
    WHERE status = 'pending';
```

The index only contains pending rows, so it stays small and cheap to maintain no matter how large the table grows.

### Unique indexes as correctness tools

Indexes aren't only for speed. A unique index is one of the strongest correctness guarantees a database offers:

```sql
CREATE UNIQUE INDEX idx_tx_external_ref
    ON transactions (external_ref)
    WHERE external_ref IS NOT NULL;
```

If a payment processor's webhook delivers the same settlement twice, the second insert fails instead of creating a duplicate transaction. Application-level "check then insert" logic can race; a unique constraint cannot.

## 6. Common Indexing Mistakes

**Indexing every column individually.** Single-column indexes on `account_id`, `created_at` and `status` are not the same as one composite index. The database may combine them, but usually less efficiently.

**Functions that prevent index use.** `WHERE DATE(created_at) = '2024-09-01'` can't use an index on `created_at`. Rewrite it as a range: `created_at >= '2024-09-01' AND created_at < '2024-09-02'`.

**Low-selectivity indexes.** An index on `status` with three possible values rarely helps on its own. The optimizer will often prefer a scan anyway.

**Random primary keys in B-trees.** Random UUIDv4 keys scatter inserts across the whole index, causing page splits and cache misses. Time-ordered identifiers (UUIDv7, ULIDs, or sequences) keep inserts at the right edge of the tree.

**Forgetting the write cost.** Each new index slows every insert and update. On a write-heavy table like a ledger, measure before adding the eighth index.

**Never checking unused indexes.** Postgres tracks index usage in `pg_stat_user_indexes`. Indexes with zero scans over weeks are pure cost.

## 7. Reading the Query Plan

Don't guess whether an index is used. Ask the database:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, amount, currency, status
FROM transactions
WHERE account_id = 42
ORDER BY created_at DESC
LIMIT 50;
```

```text
Limit  (actual time=0.041..0.093 rows=50 loops=1)
  ->  Index Only Scan using idx_tx_account_created_covering on transactions
        Index Cond: (account_id = 42)
        Heap Fetches: 0
        Buffers: shared hit=5
Planning Time: 0.120 ms
Execution Time: 0.118 ms
```

The things to look for:

- **Seq Scan** on a large table for a selective query usually means a missing or unusable index.
- **Sort** nodes on large inputs mean the index order doesn't match the query's `ORDER BY`.
- **Estimated vs actual rows** that differ wildly mean statistics are stale; run `ANALYZE`.
- **Heap Fetches** in an index-only scan mean the visibility map is behind.

## 8. Adding Indexes Safely in Production

On a busy table, a plain `CREATE INDEX` in Postgres blocks writes until it finishes, which can take many minutes on a large table. For a transactions table, that is an outage.

```sql
CREATE INDEX CONCURRENTLY idx_tx_account_created
    ON transactions (account_id, created_at DESC);
```

`CONCURRENTLY` builds the index without blocking writes. It takes longer, can't run inside a transaction, and if it fails it leaves an invalid index that must be dropped and retried. That trade-off is almost always worth it on production tables. Other databases have equivalent online index build options.

## Conclusion

Indexes are the main tool for making databases fast, and understanding what's underneath makes them easier to use well:

- **B-trees** update sorted pages in place: fast, predictable reads and range scans; random writes are their weak spot.
- **LSM-trees** append and compact: excellent write throughput; reads and compaction need care.
- **Composite indexes** should match your query's filters and sort order, equality columns first.
- **Covering and partial indexes** make hot queries cheaper and keep indexes small.
- **Unique indexes** are correctness guarantees, not just performance tools.

Every index is a trade: faster reads for slower writes and more storage. The right set of indexes comes from your real query patterns, measured, not guessed.

### What's next?

In Part 8, we'll zoom out from storage engines to the broader choice:

**SQL vs NoSQL: Choosing by Access Pattern**

We'll compare data models, transactions and scaling approaches, and look at why the access pattern, not the hype, should decide where your data lives.

---

*Further reading:*

- [PostgreSQL Documentation: Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Use The Index, Luke: SQL Indexing and Tuning](https://use-the-index-luke.com/)
- [RocksDB Wiki: Leveled Compaction](https://github.com/facebook/rocksdb/wiki/Leveled-Compaction)
- [Patrick O'Neil et al.: The Log-Structured Merge-Tree](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
