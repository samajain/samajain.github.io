---
title: "Transaction Isolation Levels in Practice"
date: 2025-03-04T21:20:00-05:00
slug: transaction-isolation-levels-in-practice
excerpt: "Read committed, repeatable read and serializable, explained through the anomalies they allow: lost updates on balances, write skew on payout limits, phantoms. How Postgres implements each, how to fix races with atomic updates, row locks and optimistic versions, and how to retry serialization failures and avoid deadlocks."
categories:
  - backend
tags:
  - databases
  - postgres
  - transactions
  - payments
  - go
series: backend-engineering-essentials
series_part: 5
---

{% include series.html %}

Most developers learn that wrapping code in a transaction makes it safe. `BEGIN`, do some reads and writes, `COMMIT`, and the database takes care of the rest.

That's only partly true. A transaction guarantees **atomicity**: all of its changes happen, or none do. Whether it's protected from **other transactions running at the same time** depends on the isolation level, and the default isolation level in most databases allows anomalies that can lose money.

Here's a bug that passes every single-threaded test:

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 42;   -- returns 100
-- application checks: 100 >= 80, OK
UPDATE accounts SET balance = 20 WHERE id = 42;
COMMIT;
```

Run two of these concurrently for two $80 withdrawals, and under the default isolation level in PostgreSQL, both can succeed. The customer withdraws $160 from a $100 account, and the final balance says $20.

In this post we'll go through the isolation levels, the anomalies each one allows, how PostgreSQL implements them, and the practical techniques for writing correct concurrent code.

## 1. The Anomalies

Isolation levels are defined by which anomalies they prevent. Here are the ones that matter in practice.

**Dirty read:** reading data written by a transaction that hasn't committed yet. If it rolls back, you acted on data that never existed.

**Non-repeatable read:** reading the same row twice in one transaction and getting different values, because another transaction committed a change in between.

**Phantom read:** running the same query twice and getting a different **set** of rows, because another transaction inserted or deleted matching rows.

**Lost update:** two transactions read the same value, both compute a new value from it, and both write. The second write overwrites the first, as if it never happened. This is the balance bug above.

**Write skew:** two transactions read overlapping data, make decisions based on it, and write to **different** rows. Each write is fine on its own; together they violate an invariant. We'll see a concrete example shortly.

## 2. The Isolation Levels

The SQL standard defines four levels. Here's what each prevents in PostgreSQL specifically:

| Level | Dirty read | Non-repeatable read | Phantom | Lost update | Write skew |
|---|---|---|---|---|---|
| Read uncommitted* | Prevented | Possible | Possible | Possible | Possible |
| **Read committed** (default) | Prevented | Possible | Possible | Possible | Possible |
| Repeatable read | Prevented | Prevented | Prevented | Prevented (error) | Possible |
| Serializable | Prevented | Prevented | Prevented | Prevented | Prevented |

\* PostgreSQL treats read uncommitted as read committed.

Other databases differ. MySQL's InnoDB defaults to repeatable read, but its implementation behaves differently from Postgres, notably around lost updates and locking reads. Always check the documentation for your specific database rather than relying on the standard's definitions.

## 3. Read Committed

In Postgres's default level, **each statement** sees a snapshot of data committed before that statement began. Different statements in the same transaction can see different data.

That's enough to prevent dirty reads, and it's often fine for simple operations. But any **read-modify-write** sequence in application code is exposed to lost updates:

```text
T1: SELECT balance → 100
                                T2: SELECT balance → 100
T1: UPDATE balance = 20
T1: COMMIT
                                T2: UPDATE balance = 20
                                T2: COMMIT
Final balance: 20. Two withdrawals of $80 succeeded.
```

T2 simply overwrote the row with the value **it** computed from its stale read. Even if T2's update had arrived while T1 still held the row lock, it would have waited and then written the same stale value: row locks on the `UPDATE` alone don't protect a value that was read earlier.

### Fix 1: Do the arithmetic in the database

The simplest and often best fix is to make the read-modify-write a single atomic statement, with the invariant in the `WHERE` clause:

```sql
UPDATE accounts
   SET balance = balance - 80
 WHERE id = 42
   AND balance >= 80;
```

When T2 runs this after T1 commits, Postgres re-evaluates the `WHERE` clause against the **latest** version of the row. The balance is now 20, the condition fails, and zero rows are updated. The application checks the affected row count and rejects the withdrawal.

A `CHECK (balance >= 0)` constraint adds a second line of defence that holds no matter what the application does.

### Fix 2: Lock the row explicitly

When the logic is too complex for a single statement, lock the row when reading it:

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 42 FOR UPDATE;
-- other transactions trying to lock this row now wait
-- ... application logic ...
UPDATE accounts SET balance = $new WHERE id = 42;
COMMIT;
```

`SELECT ... FOR UPDATE` takes a row lock that blocks other `FOR UPDATE` reads and writes on that row until the transaction ends. The second transaction waits, then reads the **updated** balance. This is **pessimistic locking**.

### Fix 3: Optimistic concurrency with a version column

For records that are read often and contended rarely, or where you can't hold a lock across user think time, use a version number:

```sql
UPDATE accounts
   SET balance = $new, version = version + 1
 WHERE id = 42 AND version = $read_version;
```

If another transaction changed the row since you read it, the version doesn't match, zero rows update, and you re-read and retry. This is **optimistic locking**: no locks held during the logic, conflicts detected at write time.

| Technique | Best when |
|---|---|
| Atomic `UPDATE` with condition | The logic fits in one statement (balances, counters, inventory) |
| `SELECT ... FOR UPDATE` | Complex logic, short transactions, real contention |
| Version column | Low contention, or long-running edits (like an admin editing a record in a UI) |

## 4. Repeatable Read (Snapshot Isolation)

In Postgres, repeatable read gives each transaction a **single snapshot** taken at its first statement. Every read in the transaction sees the database as it was at that moment, regardless of what others commit. This is usually called **snapshot isolation**.

It also detects lost updates: if a transaction tries to update a row that another transaction modified and committed after the snapshot was taken, Postgres aborts it with a serialization failure:

```text
ERROR: could not serialize access due to concurrent update
SQLSTATE: 40001
```

The application must retry the whole transaction. On retry, it gets a fresh snapshot with the new balance and makes the correct decision.

Repeatable read is great for **consistent reads**, such as generating a statement or a report where all numbers must come from the same point in time. But it doesn't prevent everything.

## 5. Write Skew

Here's a realistic example. A marketplace allows each merchant a **daily payout limit** of $10,000. Payouts are stored as rows; the limit is enforced by summing today's payouts before inserting a new one:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT COALESCE(SUM(amount), 0)
  FROM payouts
 WHERE merchant_id = 7 AND created_at >= current_date;
-- returns 6,000; requested payout is 3,000; 6,000 + 3,000 <= 10,000, OK

INSERT INTO payouts (merchant_id, amount) VALUES (7, 3000);
COMMIT;
```

Two concurrent payout requests of $3,000 each:

```text
T1: SUM → 6,000. 6,000 + 3,000 ≤ 10,000 ✓
                                     T2: SUM → 6,000. 6,000 + 3,000 ≤ 10,000 ✓
T1: INSERT payout 3,000
                                     T2: INSERT payout 3,000
T1: COMMIT ✓
                                     T2: COMMIT ✓
Today's payouts: 12,000. Limit exceeded.
```

Neither transaction modified a row the other modified. Each inserted a **new** row. So there's no write conflict for snapshot isolation to detect, and both commit. This is write skew, and it's dangerous precisely because it's invisible: no errors, no lock waits, just a violated invariant.

Other common examples in financial systems:

- A customer has several sub-accounts, and the rule is that their **combined** balance must stay non-negative.
- A trading account's total open order value must not exceed buying power, and orders are separate rows.
- At least one approver must remain on an account, and two admins each remove a different approver at the same time.

The pattern is always the same: **read a set of rows, decide based on an aggregate or condition, write a different row.**

### Fixing write skew

**Option 1: Serializable isolation.** Postgres's serializable level detects exactly this pattern and aborts one of the transactions. More on this below.

**Option 2: Lock something both transactions must touch.** Make the transactions conflict on purpose by locking a common row first:

```sql
BEGIN;
SELECT id FROM merchants WHERE id = 7 FOR UPDATE;   -- serialize payouts per merchant
SELECT COALESCE(SUM(amount), 0) FROM payouts
 WHERE merchant_id = 7 AND created_at >= current_date;
INSERT INTO payouts (merchant_id, amount) VALUES (7, 3000);
COMMIT;
```

Now the second transaction waits on the merchant row and, once the first commits, sees its payout in the sum (under read committed, each statement gets a fresh snapshot).

**Option 3: Materialize the invariant.** Keep a running total in a row (`daily_payout_totals (merchant_id, day, total)`) and update it atomically with a condition, turning write skew into an ordinary single-row update:

```sql
INSERT INTO daily_payout_totals (merchant_id, day, total)
VALUES (7, current_date, 3000)
ON CONFLICT (merchant_id, day)
DO UPDATE SET total = daily_payout_totals.total + EXCLUDED.total
     WHERE daily_payout_totals.total + EXCLUDED.total <= 10000;
-- zero rows affected → limit would be exceeded
```

Options 2 and 3 are common in practice because they work at read committed and make the concurrency control explicit in the code.

## 6. Serializable

Serializable guarantees that the result of running transactions concurrently is the same as running them **one at a time in some order**. If your logic is correct when run alone, it's correct under concurrency. That's an enormously valuable property.

PostgreSQL implements it with **Serializable Snapshot Isolation (SSI)**: transactions run on snapshots as in repeatable read, while Postgres tracks read and write dependencies between them. When it detects a pattern that could produce a non-serializable result, such as the write skew above, it aborts one transaction with SQLSTATE `40001`.

The cost:

- **Some overhead** for tracking dependencies.
- **More aborts,** including occasional false positives, which grow with contention and transaction length.
- **Every transaction must be retryable.** This is non-negotiable.

Serializable is an excellent choice for complex invariants that are hard to protect manually, as long as transactions are short and the application handles retries properly.

## 7. Retrying Serialization Failures

Any code using repeatable read or serializable, and really any code that might hit a deadlock, needs a retry wrapper that re-runs the **entire** transaction:

```go
// sqlStater is implemented by pgx's *pgconn.PgError and similar driver errors.
type sqlStater interface {
    SQLState() string
}

func isRetryable(err error) bool {
    var se sqlStater
    if errors.As(err, &se) {
        switch se.SQLState() {
        case "40001", // serialization_failure
            "40P01": // deadlock_detected
            return true
        }
    }
    return false
}

func WithTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
    const maxAttempts = 5

    for attempt := 1; ; attempt++ {
        err := runTx(ctx, db, opts, fn)
        if err == nil || !isRetryable(err) || attempt == maxAttempts {
            return err
        }

        backoff := time.Duration(rand.Int64N(int64(10*time.Millisecond) << attempt))
        select {
        case <-time.After(backoff):
        case <-ctx.Done():
            return ctx.Err()
        }
    }
}

func runTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
    tx, err := db.BeginTx(ctx, opts)
    if err != nil {
        return err
    }
    defer tx.Rollback()

    if err := fn(tx); err != nil {
        return err
    }
    return tx.Commit()
}
```

Usage:

```go
err := WithTx(ctx, db, &sql.TxOptions{Isolation: sql.LevelSerializable}, func(tx *sql.Tx) error {
    return createPayout(ctx, tx, merchantID, amount)
})
```

Rules for the function passed to `WithTx`:

- **It must be safe to run more than once.** All its effects must be inside the transaction.
- **No external side effects inside the transaction**: no HTTP calls, no emails, no message publishing. If the transaction retries, those happen twice; if it ultimately fails, they happened for nothing. Use an outbox table written in the same transaction instead.
- **Keep it short.** Long transactions hold locks longer and, under serializable, are more likely to be aborted.

## 8. Deadlocks

Row locks introduce the possibility of deadlocks. A transfer between two accounts:

```text
T1: transfer A → B             T2: transfer B → A
T1: lock A                     T2: lock B
T1: lock B (waits for T2)      T2: lock A (waits for T1)
                    deadlock
```

Postgres detects the cycle and aborts one transaction with `40P01`. The retry wrapper handles it, but frequent deadlocks hurt throughput and latency.

The standard prevention is a **consistent lock order**: always lock rows in the same order, for example by ascending ID:

```go
func transfer(ctx context.Context, tx *sql.Tx, from, to int64, amount int64) error {
    first, second := from, to
    if second < first {
        first, second = second, first
    }

    // Lock both accounts in a consistent order to avoid deadlocks.
    for _, id := range []int64{first, second} {
        if _, err := tx.ExecContext(ctx,
            `SELECT 1 FROM accounts WHERE id = $1 FOR UPDATE`, id); err != nil {
            return err
        }
    }

    res, err := tx.ExecContext(ctx,
        `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`,
        amount, from)
    if err != nil {
        return err
    }
    if n, _ := res.RowsAffected(); n == 0 {
        return ErrInsufficientFunds
    }

    _, err = tx.ExecContext(ctx,
        `UPDATE accounts SET balance = balance + $1 WHERE id = $2`, amount, to)
    return err
}
```

A single `SELECT ... WHERE id IN (...) ORDER BY id FOR UPDATE` achieves the same in one round trip. Either way, the order is what matters.

## 9. Choosing an Approach

A practical default for most backend services:

1. **Use read committed** as the baseline.
2. **Push simple invariants into single atomic statements** with conditions and constraints.
3. **Use `SELECT ... FOR UPDATE`** on a parent row to serialize operations that must not interleave, such as everything touching one account or one merchant's payouts.
4. **Use repeatable read** for multi-statement reads that need a consistent snapshot, like statements and reports.
5. **Use serializable** for complex invariants that are hard to protect manually, with short transactions and retries.
6. **Always add database constraints** (`CHECK`, `UNIQUE`, foreign keys) as a last line of defence.

And whatever you choose, **test concurrency directly**: run the same operation from dozens of goroutines against a real database and assert the invariant holds afterward. Race conditions in transaction logic don't show up in unit tests with mocks.

## Conclusion

Transactions guarantee atomicity, but isolation from concurrent transactions depends on the level:

- **Read committed** (Postgres default) allows lost updates and write skew; fix them with atomic conditional updates, row locks or version checks.
- **Repeatable read** gives a consistent snapshot and detects lost updates, but still allows write skew.
- **Write skew** happens when transactions read overlapping data and write different rows; fix it with serializable isolation, by locking a shared row, or by materializing the invariant.
- **Serializable** makes concurrent execution equivalent to serial execution, at the cost of retries.
- **Retries must re-run the whole transaction,** and transactions must not contain external side effects.
- **Consistent lock ordering** prevents deadlocks.

For money, the default isolation level is a starting point, not a guarantee.

### What's next?

In Part 6, we'll look at the resource every one of these transactions needs:

**Connection Pooling: The Hidden Bottleneck**

We'll see how to size connection pools, why more connections often means less throughput, how pool exhaustion cascades, and where proxies like PgBouncer fit.

---

*Further reading:*

- [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Documentation: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Ports and Grittner: Serializable Snapshot Isolation in PostgreSQL](https://drkp.net/papers/ssi-vldb12.pdf)
- [Designing Data-Intensive Applications, Chapter 7: Transactions](https://dataintensive.net/)
