---
title: "Zero-Downtime Schema Migrations"
date: 2025-03-28T19:25:00-04:00
slug: zero-downtime-schema-migrations
excerpt: "How a harmless-looking ALTER TABLE takes down a payments API, the lock queue that makes it worse, and the expand-and-contract pattern for changing schemas under live traffic: adding and renaming columns, changing types, batched backfills, constraints added in two steps, and indexes built concurrently."
categories:
  - backend
tags:
  - databases
  - postgres
  - migrations
  - reliability
series: backend-engineering-essentials
series_part: 7
---

{% include series.html %}

A developer adds a column to the `charges` table. The migration is one line, it ran in a second on staging, and it passed review without comment. In production, the payments API stops processing charges for four minutes.

The `ALTER TABLE` itself was fast. The problem was that it needed a brief exclusive lock, and it had to wait behind a long-running analytics query to get it. While it waited, every new query on `charges`, reads and writes alike, queued **behind the migration**. Four minutes of nothing.

Schema changes on a live system are among the most common causes of self-inflicted outages. The database is shared by every running instance of your service, you can't deploy code and schema atomically, and many DDL operations take locks that block normal traffic.

In this post we'll look at how migrations cause downtime, and at the patterns that let you change a schema under live traffic: expand and contract, safe backfills, and lock-aware DDL. Examples use PostgreSQL, but the principles apply to any relational database.

## 1. Why Migrations Cause Outages

There are two separate problems.

### Problem one: code and schema can't change at the same instant

During a rolling deploy, old and new versions of your service run side by side for minutes. And the migration runs either before or after the deploy, not at exactly the same moment. So at some point:

- **New schema, old code**, if you migrate first.
- **Old schema, new code**, if you deploy first.

If either combination breaks, you have downtime, or at least errors, during every deploy. Rolling back makes it worse: rolling back the code doesn't roll back the schema.

**Every migration must be compatible with both the code version before it and the code version after it.**

### Problem two: DDL takes locks

Most `ALTER TABLE` operations in Postgres need an `ACCESS EXCLUSIVE` lock on the table, at least briefly. That lock conflicts with everything, including plain `SELECT`s.

Some operations hold it briefly (adding a nullable column is a quick catalog change). Others hold it for as long as it takes to rewrite or scan the entire table, which on a large table can be many minutes.

### The lock queue

Even a "brief" lock can cause a long outage, because of how lock queues work:

```text
1. Long-running query holds a lock on charges         (e.g., a 3-minute report)
2. ALTER TABLE requests ACCESS EXCLUSIVE              → waits behind the report
3. Normal queries on charges request ordinary locks   → wait behind the ALTER
4. ...for the full three minutes
```

The `ALTER` would have taken a millisecond. It spent three minutes waiting, and blocked all traffic for the entire time.

**The fix: always set a lock timeout for migrations.**

```sql
SET lock_timeout = '2s';
ALTER TABLE charges ADD COLUMN risk_score INT;
```

If the lock isn't acquired within 2 seconds, the migration fails instead of blocking everything. You retry it a bit later. A failed migration is an inconvenience; a blocked table is an outage. Migration tooling should set this by default and retry with backoff.

## 2. Expand and Contract

The core pattern for any non-trivial change is **expand and contract** (also called parallel change). Instead of changing something in place, you add the new form alongside the old, migrate to it gradually, then remove the old form:

```text
1. Expand    — add the new schema element; nothing uses it yet
2. Migrate   — deploy code that writes to both old and new
3. Backfill  — copy existing data from old to new
4. Switch    — deploy code that reads from new
5. Contract  — deploy code that stops using old; then drop old
```

Each step is a separate, backward-compatible deploy. At every point, both the currently running code and the previous version work with the current schema. Each step can be rolled back on its own.

It's slower than a single migration. That's the price of never taking the system down.

## 3. Adding a Column

The simplest case, and still easy to get wrong.

**Safe:**

```sql
ALTER TABLE charges ADD COLUMN risk_score INT;            -- nullable, no default
ALTER TABLE charges ADD COLUMN source TEXT DEFAULT 'api'; -- constant default (Postgres 11+)
```

Both are metadata-only changes in modern Postgres: fast, regardless of table size. (Since Postgres 11, a constant default no longer rewrites the table.)

**Unsafe:**

```sql
-- Volatile default: rewrites every row under an exclusive lock.
ALTER TABLE charges ADD COLUMN external_id UUID DEFAULT gen_random_uuid();

-- NOT NULL without a default on a table with rows fails;
-- adding NOT NULL later requires a full table scan under lock (see below).
ALTER TABLE charges ADD COLUMN region TEXT NOT NULL;
```

And on the code side: old code doesn't know about the new column. As long as it doesn't use `SELECT *` mapped strictly into structs, or `INSERT` without column names, that's fine. Always name columns explicitly in application queries.

## 4. Renaming a Column

Renaming looks instant, and the `ALTER` itself is. But the moment it runs, every running instance of the old code that references the old name starts failing.

Expand and contract instead. Say we're renaming `charges.amount_cents` to `charges.amount`:

```text
Step 1 (migration):  ADD COLUMN amount BIGINT
Step 2 (deploy):     code writes both amount_cents and amount; reads amount_cents
Step 3 (backfill):   UPDATE ... SET amount = amount_cents WHERE amount IS NULL  (in batches)
Step 4 (deploy):     code reads amount; still writes both
Step 5 (deploy):     code reads and writes amount only
Step 6 (migration):  DROP COLUMN amount_cents
```

Six steps for a rename. In practice many teams decide a rename isn't worth it, and live with the old name or alias it in the application layer. That's a legitimate choice. The important thing is not to do it in one step.

A trigger that copies writes from the old column to the new one can replace step 2's dual writes, which helps when many code paths write to the table. It's more database magic to maintain, but sometimes worth it.

## 5. Changing a Column's Type

Changing a column type in place often rewrites the whole table under an exclusive lock:

```sql
-- Rewrites the table (INT → BIGINT), blocking all access while it runs.
ALTER TABLE ledger_entries ALTER COLUMN id TYPE BIGINT;
```

A few type changes are metadata-only in Postgres, such as increasing a `VARCHAR` length limit or changing `VARCHAR(n)` to `TEXT`. Most aren't.

For everything else, use expand and contract with a new column. The `INT` → `BIGINT` primary key migration is a famous example: tables created with 32-bit integer IDs run out at about 2.1 billion rows, and migrating a live primary key on a multi-billion-row ledger is a multi-week project of new columns, triggers, backfills and a carefully staged switchover. It's a good argument for using `BIGINT` IDs from day one.

## 6. Backfilling Data Safely

Backfills are where migrations quietly hurt production. A single statement like:

```sql
UPDATE charges SET amount = amount_cents WHERE amount IS NULL;
```

on a 500-million-row table runs as **one transaction** that:

- Holds row locks on everything it touches until it finishes, blocking concurrent updates to those rows.
- Generates a huge amount of WAL, which can lag replicas badly.
- Creates dead tuples for every row, bloating the table until vacuum catches up.
- Has to roll back entirely if it fails three hours in.

Backfill in **small batches** instead, each in its own short transaction, with a pause between batches:

```go
func backfillAmount(ctx context.Context, db *sql.DB) error {
    const batchSize = 5_000
    var lastID int64

    for {
        var maxID sql.NullInt64
        err := db.QueryRowContext(ctx, `
            WITH batch AS (
                SELECT id FROM charges
                 WHERE id > $1 AND amount IS NULL
                 ORDER BY id
                 LIMIT $2
            ), updated AS (
                UPDATE charges c
                   SET amount = c.amount_cents
                  FROM batch
                 WHERE c.id = batch.id
                RETURNING c.id
            )
            SELECT max(id) FROM updated`,
            lastID, batchSize).Scan(&maxID)
        if err != nil {
            return err
        }
        if !maxID.Valid {
            return nil // nothing left to backfill
        }
        lastID = maxID.Int64

        // Give replicas, vacuum and live traffic room to breathe.
        select {
        case <-time.After(100 * time.Millisecond):
        case <-ctx.Done():
            return ctx.Err()
        }
    }
}
```

Good backfill hygiene:

- **Walk by primary key** (keyset, as in the pagination post), never by `OFFSET`.
- **Make it resumable.** If it stops, it should continue from where it left off. The `amount IS NULL` condition makes this one idempotent.
- **Throttle based on health,** not just a fixed sleep. Watch replica lag and slow down or pause when it grows.
- **Run it as a background job,** not inside the migration tool, so deploys aren't blocked for hours.
- **Remember the dual writes.** New rows written during the backfill must already be getting the new column, or the backfill never finishes.

## 7. Adding Constraints

Constraints protect data integrity, which is especially important in financial systems. But adding one to an existing table normally requires validating every row, under a lock that blocks writes.

Postgres lets you split this into two steps:

```sql
-- Step 1: add the constraint without checking existing rows.
-- Fast; enforced immediately for new and updated rows.
ALTER TABLE charges
    ADD CONSTRAINT charges_amount_positive CHECK (amount > 0) NOT VALID;

-- Step 2: validate existing rows. Scans the table, but only takes a lock
-- that allows normal reads and writes to continue.
ALTER TABLE charges VALIDATE CONSTRAINT charges_amount_positive;
```

The same works for foreign keys.

**`NOT NULL`** is the tricky one. `ALTER COLUMN ... SET NOT NULL` scans the whole table under an exclusive lock. Since Postgres 12, it can skip the scan if a validated `CHECK (column IS NOT NULL)` constraint already exists:

```sql
ALTER TABLE charges ADD CONSTRAINT charges_amount_not_null
    CHECK (amount IS NOT NULL) NOT VALID;
ALTER TABLE charges VALIDATE CONSTRAINT charges_amount_not_null;
ALTER TABLE charges ALTER COLUMN amount SET NOT NULL;   -- fast: uses the CHECK
ALTER TABLE charges DROP CONSTRAINT charges_amount_not_null;
```

**Unique constraints** need a unique index. Build the index concurrently first, then attach it:

```sql
CREATE UNIQUE INDEX CONCURRENTLY charges_external_ref_key ON charges (external_ref);
ALTER TABLE charges ADD CONSTRAINT charges_external_ref_unique
    UNIQUE USING INDEX charges_external_ref_key;
```

## 8. Indexes

As covered in the [indexing post](/2024/database-indexing-b-trees-vs-lsm-trees/), always build indexes on live tables with `CONCURRENTLY`:

```sql
CREATE INDEX CONCURRENTLY idx_charges_customer ON charges (customer_id);
DROP INDEX CONCURRENTLY idx_charges_old;
```

Remember that `CREATE INDEX CONCURRENTLY`:

- Can't run inside a transaction block. Many migration tools wrap each migration in a transaction by default, so you need to disable that for these migrations.
- Takes longer, and does two passes over the table.
- Leaves an `INVALID` index behind if it fails. Check for invalid indexes and drop them before retrying.

## 9. Dropping Things

Dropping a column or table is the **last** step of a contract phase, never the first.

Before dropping:

1. Deploy code that no longer reads or writes it.
2. Wait. Make sure no running instance, background job, report or other service still references it. Query logs and `pg_stat_statements` can help confirm.
3. Consider a "soft drop" first: rename the table, or revoke access, so anything still using it fails loudly and can be reverted quickly.
4. Then drop.

Dropping a column in Postgres is a fast metadata change; the space is reclaimed later. Dropping a large table is also fast but can briefly block on locks, so the same `lock_timeout` rule applies.

And for financial data, check retention requirements before dropping anything. "We don't use this column anymore" isn't the same as "we're allowed to delete this data."

## 10. Making It a Process

Individual techniques are easy to forget under deadline pressure. Make safe migrations the default:

- **Lint migrations in CI.** Tools like `squawk` for Postgres flag dangerous operations: non-concurrent index creation, volatile defaults, `SET NOT NULL`, missing `lock_timeout`, type changes.
- **Separate schema changes from code changes.** A migration ships in its own deploy, ahead of the code that needs it.
- **Never edit an applied migration.** Write a new one.
- **Test against production-sized data.** A migration that takes 50 ms on staging's 10,000 rows can take 50 minutes on production's 500 million.
- **Have a rollback plan for each step,** and know which steps are irreversible (drops, destructive backfills).
- **Run long operations off-peak,** and watch replica lag, lock waits and error rates while they run.

## Conclusion

Zero-downtime migrations come down to two rules: **never break the running code**, and **never block live traffic**.

- **Set `lock_timeout`** on every migration so a lock wait fails instead of queueing all traffic behind it.
- **Use expand and contract** for renames, type changes and anything that isn't purely additive.
- **Add columns** as nullable or with constant defaults; avoid volatile defaults and immediate `NOT NULL`.
- **Backfill in small, resumable, throttled batches,** walking the primary key.
- **Add constraints with `NOT VALID`, then `VALIDATE`;** build indexes `CONCURRENTLY`.
- **Drop last,** after confirming nothing uses it and that retention rules allow it.

It takes more steps than a single `ALTER TABLE`. For a database that processes payments around the clock, there's no maintenance window to hide in.

### What's next?

In Part 8, we'll compare the protocols services use to talk to each other and to their clients:

**REST vs gRPC vs GraphQL**

We'll look at performance, schema evolution, tooling and the needs of different clients, and why many systems end up using more than one.

---

*Further reading:*

- [PostgreSQL Documentation: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL Documentation: Explicit Locking, Table-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-TABLES)
- [Martin Fowler: Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)
- [Squawk: Linter for Postgres Migrations](https://squawkhq.com/)
