---
title: "Background Jobs Done Right"
date: 2025-04-29T21:10:00-04:00
slug: background-jobs-done-right
excerpt: "Designing background jobs that survive crashes, retries and deploys: enqueueing atomically with the business change, a Postgres job queue with SKIP LOCKED and leases, retries and poison jobs, jobs that are safe to run twice, checkpoints for long jobs, and recurring jobs like daily settlement that must run exactly once per period."
categories:
  - backend
tags:
  - backend
  - postgres
  - reliability
  - payments
  - go
series: backend-engineering-essentials
series_part: 10
---

{% include series.html %}

Much of the important work in a financial system happens after the request returns.

A payout is requested in an API call, but the bank transfer is submitted by a job. A trade executes in milliseconds, but the confirmation email, the tax lot update and the statement entry happen later. Every night, a settlement job reconciles the day's card transactions against the processor's files. Every month, statements are generated for millions of accounts.

Background jobs are where a lot of systems quietly lose reliability. A job that runs twice sends a payout twice. A job that never runs leaves a customer's money in limbo. A job that crashes halfway through a batch leaves half the accounts processed and no record of which half.

In this final part of the series, we'll look at how to design background jobs that survive crashes, retries and deploys, using a PostgreSQL-backed queue as the running example.

## 1. What Makes Jobs Hard

Background jobs face every failure mode we've discussed in this series, with less visibility:

- **The process can crash at any point,** including after doing the work but before recording that it's done.
- **Jobs get retried,** so they may run more than once.
- **Jobs get delayed,** sometimes by hours, if workers are down or the queue backs up.
- **Nobody is watching.** A failed API request produces an error the client sees. A failed job produces... a log line, if you're lucky.

The design goals follow from that:

1. A job that should run is **never lost**.
2. A job that runs twice causes **no harm**.
3. A job that fails is **retried**, and eventually **surfaced** to a human.
4. A long job that's interrupted **resumes** instead of starting over or leaving a mess.
5. You can **see** what the job system is doing.

## 2. Enqueue Atomically With the Business Change

The first way to lose a job is to enqueue it separately from the change that requires it:

```go
// Broken: if the process crashes between these lines, the payout
// exists but its job doesn't, and nobody will ever submit it.
tx.Commit()
queue.Enqueue("submit_payout", payoutID)
```

Swap the order and you get the opposite problem: a job for a payout that was rolled back.

The fix is the same principle as the transactional outbox: **write the job in the same transaction as the business change.** If your queue lives in the same database, that's trivial:

```sql
BEGIN;
INSERT INTO payouts (id, merchant_id, amount, currency, status)
VALUES ('po_7Hk2', 'acct_19', 250000, 'cad', 'pending');

INSERT INTO jobs (kind, payload, run_at)
VALUES ('submit_payout', '{"payout_id": "po_7Hk2"}', now());
COMMIT;
```

Either both exist or neither does. If your job queue is an external system like SQS or Redis, write to an outbox table in the transaction and have a relay move entries into the queue.

This is a big reason Postgres-backed job queues are popular in transactional systems: transactional enqueueing comes for free.

## 3. A Postgres Job Queue

A minimal schema:

```sql
CREATE TABLE jobs (
    id            BIGSERIAL PRIMARY KEY,
    kind          TEXT        NOT NULL,
    payload       JSONB       NOT NULL,
    unique_key    TEXT,                      -- optional deduplication
    status        TEXT        NOT NULL DEFAULT 'queued',  -- queued, running, done, failed
    attempts      INT         NOT NULL DEFAULT 0,
    max_attempts  INT         NOT NULL DEFAULT 10,
    run_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    locked_until  TIMESTAMPTZ,
    last_error    TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX jobs_ready ON jobs (run_at) WHERE status IN ('queued', 'running');
CREATE UNIQUE INDEX jobs_unique_key ON jobs (unique_key) WHERE unique_key IS NOT NULL;
```

### Claiming jobs with SKIP LOCKED

Many workers poll the same table. Each needs to claim jobs without two workers getting the same one, and without workers blocking each other. `FOR UPDATE SKIP LOCKED` does exactly that: each worker locks the rows it selects and skips rows already locked by others.

```go
const leaseDuration = 5 * time.Minute

type Job struct {
    ID       int64
    Kind     string
    Payload  []byte
    Attempts int
}

func (q *Queue) Claim(ctx context.Context, limit int) ([]Job, error) {
    rows, err := q.db.QueryContext(ctx, `
        UPDATE jobs
           SET status = 'running',
               attempts = attempts + 1,
               locked_until = now() + $2 * interval '1 second'
         WHERE id IN (
               SELECT id FROM jobs
                WHERE run_at <= now()
                  AND (status = 'queued'
                       OR (status = 'running' AND locked_until < now()))
                ORDER BY run_at
                LIMIT $1
                FOR UPDATE SKIP LOCKED
         )
        RETURNING id, kind, payload, attempts`,
        limit, leaseDuration.Seconds())
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var jobs []Job
    for rows.Next() {
        var j Job
        if err := rows.Scan(&j.ID, &j.Kind, &j.Payload, &j.Attempts); err != nil {
            return nil, err
        }
        jobs = append(jobs, j)
    }
    return jobs, rows.Err()
}
```

Note what the claim does **not** do: it doesn't keep a transaction open while the job runs. It claims the job, sets a **lease** (`locked_until`), and commits immediately. Holding a transaction open for the duration of a job would tie up a connection, as we saw in the connection pooling post, and hold locks for minutes.

### Leases

The lease is how crashed workers are handled. If a worker dies mid-job, its jobs stay `running` until `locked_until` passes, and then become claimable again by another worker. This is the same idea as SQS's visibility timeout.

The trade-off is the usual one:

- **Too short:** a slow but healthy job's lease expires while it's still running, and a second worker starts the same job concurrently.
- **Too long:** a crashed worker's jobs wait a long time before anyone retries them.

For jobs with unpredictable duration, have the worker **renew** the lease periodically (a heartbeat), and keep the base lease short.

### Completing and failing

```go
func (q *Queue) Complete(ctx context.Context, id int64) error {
    _, err := q.db.ExecContext(ctx,
        `UPDATE jobs SET status = 'done', locked_until = NULL WHERE id = $1`, id)
    return err
}

func (q *Queue) Fail(ctx context.Context, j Job, jobErr error) error {
    backoff := min(time.Duration(1<<min(j.Attempts, 16))*time.Second, 6*time.Hour)
    backoff = backoff/2 + time.Duration(rand.Int64N(int64(backoff/2)+1))

    _, err := q.db.ExecContext(ctx, `
        UPDATE jobs
           SET status = CASE WHEN attempts >= max_attempts THEN 'failed' ELSE 'queued' END,
               run_at = now() + $2 * interval '1 second',
               locked_until = NULL,
               last_error = $3
         WHERE id = $1`,
        j.ID, backoff.Seconds(), jobErr.Error())
    return err
}
```

Failed jobs are rescheduled with exponential backoff and jitter. After `max_attempts`, they're marked `failed` and stay in the table for investigation and manual retry. That's the job queue equivalent of a dead-letter queue.

Done jobs should be deleted or archived periodically, in batches, so the table and its indexes stay small.

## 4. Jobs Must Be Safe to Run Twice

With leases, retries and crashes, every job will occasionally run more than once. There's no way around it with at-least-once processing, so every job must be **idempotent**.

Consider the payout job:

```go
// Unsafe: a retry after a crash submits the payout to the bank again.
func submitPayout(ctx context.Context, payoutID string) error {
    p, err := store.GetPayout(ctx, payoutID)
    if err != nil {
        return err
    }
    if err := bank.SubmitTransfer(ctx, p.Amount, p.Destination); err != nil {
        return err
    }
    return store.MarkSubmitted(ctx, payoutID)
}
```

If the process crashes after `SubmitTransfer` succeeds but before `MarkSubmitted`, the retry sends the money again.

A safer version checks state, and uses an idempotency key the bank recognizes:

```go
func submitPayout(ctx context.Context, payoutID string) error {
    p, err := store.GetPayout(ctx, payoutID)
    if err != nil {
        return err
    }

    switch p.Status {
    case "submitted", "paid", "failed":
        return nil // already done; nothing to do
    }

    // The payout ID is a stable idempotency key: if a previous attempt
    // reached the bank, the bank returns the original transfer instead
    // of creating a new one.
    transfer, err := bank.SubmitTransfer(ctx, bank.TransferRequest{
        IdempotencyKey: p.ID,
        Amount:         p.Amount,
        Destination:    p.Destination,
    })
    if err != nil {
        return err // retried later with the same key
    }

    return store.MarkSubmitted(ctx, payoutID, transfer.Reference)
}
```

The general techniques for idempotent jobs:

- **Check current state first** and skip work that's already done.
- **Use stable idempotency keys** (derived from the job's subject, like the payout ID) for external calls, never random keys generated per attempt.
- **Make local writes conditional**, for example `UPDATE ... WHERE status = 'pending'`, so a duplicate run can't move state backwards or apply twice.
- **Record side effects with unique constraints**, so a duplicate insert fails instead of creating a second ledger entry.

If an external system doesn't support idempotency keys, you're back to the unknown-outcome problem from the [timeouts post](/2024/timeouts-and-retries-fundamentals/): record that an attempt is in progress, and on retry, **query** the external system for the outcome before trying again.

## 5. Poison Jobs

A **poison job** fails every time it runs: malformed payload, a reference to a record that no longer exists, a bug triggered by specific data. Without limits, it retries forever, consuming capacity and filling logs.

Defences:

- **`max_attempts`**, after which the job is parked as `failed`.
- **Classify errors.** Permanent errors (invalid payload, record not found) should fail immediately rather than burning through retries. The same `PermanentError` pattern from the event-driven post works here.
- **Alert on failed jobs,** especially for job kinds that move money. A failed payout job is an incident; a failed analytics job is a ticket.
- **Make failed jobs easy to inspect and retry** after fixing the cause.

## 6. Long-Running Jobs and Checkpoints

Some jobs process a lot of data: generating monthly statements for two million accounts, or reconciling a day's worth of card transactions against a processor's settlement file.

Running that as one job that loops over everything has problems:

- A crash at 80% means starting over, and possibly redoing side effects for the first 80%.
- A deploy interrupts it.
- It holds one worker for hours, and you can't parallelize it.

Better approaches:

**Split into many small jobs.** A parent job enqueues one child job per account, or per batch of 1,000 accounts. Each child is small, independent, idempotent and retried on its own. Progress is visible as the count of completed children.

```go
func enqueueStatementJobs(ctx context.Context, tx *sql.Tx, month string) error {
    _, err := tx.ExecContext(ctx, `
        INSERT INTO jobs (kind, payload, unique_key)
        SELECT 'generate_statement',
               jsonb_build_object('account_id', id, 'month', $1::text),
               'statement:' || $1 || ':' || id
          FROM accounts
         WHERE status = 'active'
        ON CONFLICT (unique_key) WHERE unique_key IS NOT NULL DO NOTHING`,
        month)
    return err
}
```

The `unique_key` makes the fan-out itself idempotent: running the parent twice doesn't create duplicate statement jobs.

**Or checkpoint progress.** When a job must process data sequentially, for example a settlement file that must be read in order, record a checkpoint (the last processed line or record ID) every batch, in the same transaction as that batch's writes. On restart, resume from the checkpoint. This is the same idea as the recovery points we used for idempotency keys.

**Respect cancellation.** Long jobs should check their context between batches and stop cleanly on shutdown, leaving a checkpoint, rather than being killed mid-batch:

```go
for {
    select {
    case <-ctx.Done():
        return ctx.Err() // lease expires; another worker resumes from the checkpoint
    default:
    }

    done, err := processNextBatch(ctx, checkpoint)
    if err != nil || done {
        return err
    }
}
```

## 7. Recurring Jobs

"Run settlement every day at 02:00." "Generate statements on the first of the month." Recurring jobs need exactly one run per period, no matter how many scheduler instances exist or how many times they restart.

Running cron on every instance runs the job once per instance. Running it on one special instance makes that instance a single point of failure.

A robust approach is to make **each scheduled run a row with a unique key for its period**:

```go
func scheduleDailySettlement(ctx context.Context, db *sql.DB, day time.Time) error {
    _, err := db.ExecContext(ctx, `
        INSERT INTO jobs (kind, payload, unique_key, run_at)
        VALUES ('daily_settlement',
                jsonb_build_object('date', $1::text),
                'daily_settlement:' || $1,
                $2)
        ON CONFLICT (unique_key) WHERE unique_key IS NOT NULL DO NOTHING`,
        day.Format("2006-01-02"), day.Add(2*time.Hour))
    return err
}
```

Every scheduler instance can try to insert tomorrow's settlement job; only one insert succeeds. If the scheduler was down and missed a period, it can insert the missing periods on startup, and the unique keys prevent duplicates. The job itself then runs through the normal queue, with retries and visibility.

Make the job's **input** the period, not "now." A settlement job for `2025-04-28` must process April 28th's data whether it runs at 02:00 on the 29th or, after an outage, at 15:00 on the 30th.

## 8. Priorities and Isolation

Not all jobs are equal. A payout submission is more urgent than a marketing email; a fraud-check job more urgent than a nightly report.

- **Separate queues or worker pools by priority and kind,** so a flood of low-priority jobs (say, a backfill enqueueing ten million rows) can't delay payouts.
- **Rate-limit jobs that call external systems,** respecting the partner's limits and your own connection budgets.
- **Cap concurrency per job kind** to protect shared resources like the database.

This is the bulkhead pattern again: compartments that keep one workload from sinking the others.

## 9. When to Use Something Other Than Postgres

A Postgres-backed queue is a great default for transactional systems at moderate scale: transactional enqueueing, no new infrastructure, easy inspection with SQL. Libraries exist in most languages that implement the patterns above properly.

It has limits:

- **Throughput.** Thousands of jobs per second is fine; hundreds of thousands per second will strain the database, especially with polling and the dead tuples left behind by frequent updates.
- **It shares the database** with your primary workload. A job backlog becomes database load.

At higher scale, dedicated systems (SQS, RabbitMQ, Redis-based queues, or workflow engines like Temporal for long-running multi-step processes) are often better, with an outbox to keep enqueueing transactional. The design principles (atomic enqueueing, leases, idempotent jobs, retries with backoff, poison-job handling) are the same regardless of the backend.

## 10. Observability

Background jobs fail silently unless you make them loud. Track:

| Metric | Why |
|---|---|
| Queue depth per kind | Is work piling up? |
| **Age of the oldest ready job** | The single best signal of a stuck or under-provisioned queue |
| Job duration (p50, p99) per kind | Lease sizing, performance regressions |
| Failure and retry rates per kind | Bugs, failing dependencies |
| Failed (dead) jobs | Things needing human attention |
| Lease expirations | Workers crashing, or leases too short |

Alert on the age of the oldest job for critical kinds. "The oldest pending payout job is 45 minutes old" is a far better alert than "queue depth > 1,000."

## Conclusion

Background jobs are where reliability is won or lost out of sight:

- **Enqueue in the same transaction** as the business change, or via an outbox.
- **Claim with `SKIP LOCKED` and leases,** never holding a transaction open while a job runs.
- **Make every job idempotent:** check state, use stable idempotency keys, make writes conditional.
- **Retry with backoff, cap attempts,** and surface poison jobs to humans.
- **Break long work into small jobs** or checkpoint progress, and respect cancellation.
- **Give recurring jobs a unique key per period** so they run exactly once, even with many schedulers.
- **Isolate by priority** and **alert on the age of the oldest job.**

---

## Closing the Series

This series covered the everyday craft of backend engineering: designing APIs that survive their clients, idempotency keys, representing money, pagination, transaction isolation, connection pooling, zero-downtime migrations, choosing between REST, gRPC and GraphQL, reliable webhooks and background jobs.

If one idea connects all ten posts, it's this: **assume every operation can be interrupted, repeated or run concurrently, and design so that none of those cause harm.** Idempotency keys, recovery points, conditional updates, leases, outboxes and unique constraints are all different tools for the same job.

Next, I'll go deeper into distributed data: sagas, clocks, leader election and leases, quorums, CRDTs, change data capture, event sourcing, and the myth of exactly-once.

---

*Further reading:*

- [PostgreSQL Documentation: SELECT, The Locking Clause (SKIP LOCKED)](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Brandur Leach: Transactionally Staged Job Drains in Postgres](https://brandur.org/job-drain)
- [Amazon SQS Developer Guide: Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Temporal Documentation: What is a Durable Execution?](https://docs.temporal.io/temporal)
