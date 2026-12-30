---
title: "Connection Pooling: The Hidden Bottleneck"
date: 2025-03-18T20:05:00-04:00
slug: connection-pooling-the-hidden-bottleneck
excerpt: "Why database connections are expensive, how to size a pool with Little's Law instead of guesswork, why more connections often means less throughput, how autoscaling multiplies connections past the database's limit, how pool exhaustion cascades, and where PgBouncer fits. With Go's database/sql settings and the metrics worth watching."
categories:
  - backend
tags:
  - databases
  - postgres
  - performance
  - reliability
  - go
series: backend-engineering-essentials
series_part: 6
---

{% include series.html %}

The payments API is slow. p99 latency has gone from 150 ms to 4 seconds. The database dashboard shows CPU at 30%, queries averaging 3 ms, plenty of headroom. The API servers are mostly idle too.

So where is the time going?

It's going into waiting for a database connection. Every request needs one, the pool has 20, and a handful of slow requests are holding them. Everyone else queues. The database isn't the bottleneck, and neither are the servers. The pool is.

Connection pools are one of the most important, and most often misconfigured, components in a backend service. In this post we'll look at why they exist, how to size them, how they fail, and how to configure them in Go.

## 1. Why Connections Are Expensive

Opening a database connection involves:

- A TCP handshake.
- A TLS handshake (you should be using TLS).
- Authentication.
- Session setup on the server.

That's several network round trips, often 5–20 ms or more, before the first query runs. Doing that on every request would add significant latency.

On the server side, connections cost more than you might expect. **PostgreSQL uses a separate operating system process per connection**, each with its own memory. Thousands of connections mean thousands of processes, a lot of memory, and contention in shared structures. Postgres's `max_connections` is typically set in the low hundreds for good reason. Other databases are lighter per connection, but none of them handle unlimited connections well.

A **connection pool** keeps a set of open connections and lends them to requests. A request borrows a connection, runs its queries, and returns it. The setup cost is paid once per connection, not once per request.

## 2. Sizing a Pool with Little's Law

How many connections do you need? Not "as many as possible." Use Little's Law from the [latency post](/2024/latency-throughput-and-the-tail/):

```text
connections in use = queries per second × average time each query holds a connection
```

For a service doing 2,000 queries per second at 5 ms each:

```text
2,000 × 0.005 s = 10 connections in use on average
```

Give it headroom for bursts and variance, say 2–3x, and a pool of 20–30 is plenty. Not 200.

The crucial detail is "time each query **holds** a connection." That's not just query execution time. It includes:

- Network round trips between the application and the database.
- Time spent in application code while a transaction is open.
- Any waiting done while holding the connection.

That last one causes most pool problems, as we'll see.

## 3. More Connections, Less Throughput

It's tempting to fix pool waits by raising the pool size. Often this makes things worse.

A database server has a fixed number of CPU cores and a fixed amount of disk I/O. If it has 16 cores, at most 16 queries can actually execute at any instant. Additional concurrent queries don't run faster; they compete for CPU, locks, buffers and I/O, adding context switching and contention.

Past a certain point, throughput flattens and then **falls**, while latency rises:

```text
Active connections:   16     64     256    1024
Throughput (qps):     9k     10k    8k     5k
p99 latency:          8 ms   25 ms  120 ms 900 ms
```

The numbers are illustrative, but the shape is real and well documented. A small pool with a short queue in front of it usually outperforms a large pool, because the database works on a manageable amount at a time and finishes each piece faster.

A widely cited starting point, from the HikariCP project's guidance for Postgres, is roughly `(cores × 2) + effective spindle count` **for the whole database**. For a 16-core server with SSDs, that's somewhere around 30–40 active connections, total, across all clients. That's a starting point for load testing, not a law, but it's a useful reminder that the right number is small.

## 4. The Fleet Multiplies Everything

Pool size is configured per application instance. The database sees the **sum** across every instance of every service.

```text
Payments API:      40 instances × 20 connections = 800
Ledger service:    10 instances × 20 connections = 200
Reconciliation:     5 instances × 10 connections =  50
Admin tools:        3 instances × 10 connections =  30
                                         Total  = 1,080
Postgres max_connections:                          500
```

Everything looks fine with a few instances. Then autoscaling kicks in during a traffic spike, the payments API scales from 40 to 80 instances, and the database runs out of connections at exactly the moment you need it most. New instances fail their readiness checks or error on every request.

Defences:

- **Budget connections centrally.** Treat database connections like any other capacity: allocate a budget per service and derive per-instance pool sizes from the maximum instance count, not the typical one.
- **Cap autoscaling** so that maximum instances × pool size fits within the budget.
- **Put a pooling proxy in front of the database** (more on PgBouncer below), so application instances share a smaller set of real database connections.

## 5. How Pool Exhaustion Cascades

Here's the failure mode from the introduction, step by step:

1. A query becomes slow, perhaps because of a missing index or a lock wait. It now holds its connection for 2 seconds instead of 5 ms.
2. Little's Law takes over. At the same request rate, more connections are in use. The pool runs out.
3. New requests **wait for a connection**. Their latency now includes queue time, even if their own query is fast.
4. Requests start hitting their timeouts. Clients retry, adding more load.
5. Health checks that touch the database also wait, so instances look unhealthy and get removed from the load balancer, concentrating traffic on fewer instances.

One slow query has made the entire service slow, and every endpoint that needs the database is affected, not just the one with the slow query.

### Holding connections during external calls

The most common cause isn't slow queries. It's code that holds a connection, usually inside a transaction, while doing something slow that has nothing to do with the database:

```go
// Anti-pattern: a database transaction held open across a network call.
tx, _ := db.BeginTx(ctx, nil)
insertPendingCharge(ctx, tx, charge)

result, err := cardNetwork.Authorize(ctx, charge) // 300 ms – 2 s, holding the connection

updateCharge(ctx, tx, charge.ID, result)
tx.Commit()
```

If the card network slows down to 2 seconds, every in-flight charge holds a connection for 2 seconds. At 500 charges per second, that's 1,000 connections needed. The pool exhausts, and now even requests that only need a 2 ms read, like checking a charge's status, can't get a connection.

The fix is to never hold a connection across an external call:

```go
// Step 1: short transaction.
if err := WithTx(ctx, db, nil, func(tx *sql.Tx) error {
    return insertPendingCharge(ctx, tx, charge)
}); err != nil {
    return err
}

// Step 2: external call, no connection held.
result, err := cardNetwork.Authorize(ctx, charge)

// Step 3: another short transaction.
return WithTx(ctx, db, nil, func(tx *sql.Tx) error {
    return recordOutcome(ctx, tx, charge.ID, result, err)
})
```

This is the same multi-step structure we used for idempotency keys in Part 2, and the same reasoning applies: external calls go **between** transactions, never inside them.

## 6. Configuring database/sql in Go

Go's `database/sql` package includes a pool. Its defaults are not production-ready: by default there's **no limit** on open connections.

```go
db, err := sql.Open("pgx", dsn)
if err != nil {
    return err
}

// Hard cap on connections to the database from this instance.
db.SetMaxOpenConns(20)

// Keep some connections warm; idle connections above this are closed.
db.SetMaxIdleConns(20)

// Recycle connections periodically, so load balancers, failovers and
// credential rotation don't leave stale connections in the pool forever.
db.SetConnMaxLifetime(30 * time.Minute)

// Close connections that sit idle for a while.
db.SetConnMaxIdleTime(5 * time.Minute)
```

Notes on each:

- **`MaxOpenConns`** is the important one. Unlimited means a traffic spike opens as many connections as there are concurrent requests, until the database refuses.
- **`MaxIdleConns`** defaults to 2. With `MaxOpenConns` at 20, bursts would constantly open and close connections. Setting it equal to `MaxOpenConns` (or close) keeps the pool warm.
- **`ConnMaxLifetime`** ensures connections are eventually replaced. After a database failover, connections to the old primary otherwise linger. Add some jitter across instances, or they'll all reconnect at the same moment.
- **`ConnMaxIdleTime`** shrinks the pool after a burst.

### Bound the wait

When the pool is exhausted, `database/sql` makes callers wait for a connection, indefinitely unless the context has a deadline. Always pass a context with a timeout, so that waiting for a connection counts against the request's latency budget instead of hanging:

```go
ctx, cancel := context.WithTimeout(r.Context(), 500*time.Millisecond)
defer cancel()

row := db.QueryRowContext(ctx, `SELECT status FROM charges WHERE id = $1`, id)
```

If no connection becomes available in time, the call fails fast with a context error, and the service can return a `503` instead of piling up waiting goroutines.

### Don't leak connections

A connection returns to the pool only when you're done with it. Common leaks:

- Not calling `rows.Close()` (always `defer rows.Close()` right after a successful `Query`).
- Not consuming or closing rows when returning early from a loop.
- Starting a transaction and returning on an error path without `Rollback()` (always `defer tx.Rollback()`; it's a no-op after a successful commit).

## 7. Measure the Pool

`db.Stats()` exposes exactly what you need. Export it as metrics:

```go
func reportPoolStats(db *sql.DB, name string) {
    s := db.Stats()
    poolOpen.WithLabelValues(name).Set(float64(s.OpenConnections))
    poolInUse.WithLabelValues(name).Set(float64(s.InUse))
    poolIdle.WithLabelValues(name).Set(float64(s.Idle))
    poolWaitCount.WithLabelValues(name).Set(float64(s.WaitCount))
    poolWaitSeconds.WithLabelValues(name).Set(s.WaitDuration.Seconds())
}
```

The two most important signals:

- **`InUse` close to `MaxOpenConns`:** the pool is saturated.
- **`WaitCount` and `WaitDuration` increasing:** requests are queueing for connections. This is the early warning for the cascade described above, and it often appears before the database itself looks stressed.

On the database side, watch total connections against `max_connections`, and in Postgres, look at `pg_stat_activity` for connections stuck in `idle in transaction`, which almost always means application code holding a transaction open while doing something else.

## 8. Pooling Proxies: PgBouncer

When many application instances each hold their own pool, the database sees a large number of mostly idle connections. A **pooling proxy** like PgBouncer sits between the applications and Postgres:

```text
[App instances × 80, 20 conns each = 1,600 client connections]
                    |
                    v
              [ PgBouncer ]
                    |
                    v
      [ Postgres: 40 server connections ]
```

PgBouncer accepts many cheap client connections and multiplexes them onto a small number of real server connections. It supports three modes:

| Mode | Server connection assigned for | Notes |
|---|---|---|
| Session | The client's whole session | Safe for everything; little multiplexing benefit |
| **Transaction** | One transaction | Big multiplexing benefit; most common choice |
| Statement | One statement | Multi-statement transactions not allowed |

Transaction mode is where the benefit is, and it comes with caveats. Because consecutive transactions from the same client may run on different server connections, **session-level state doesn't carry over**:

- `SET` commands for session variables (use `SET LOCAL` inside a transaction instead).
- Session-level advisory locks.
- `LISTEN`/`NOTIFY`.
- Temporary tables across transactions.
- Prepared statements, historically. Recent PgBouncer versions support protocol-level prepared statements in transaction mode, but check your version and driver configuration.

Managed alternatives exist too, such as AWS RDS Proxy, and some drivers and databases provide built-in multiplexing. The principle is the same: decouple the number of application connections from the number of database connections.

## 9. Separate Pools for Separate Workloads

A single shared pool lets one workload starve another. A slow reporting query or a bulk backfill can consume every connection and block the payment path.

Give critical and non-critical work their own pools, each with its own size:

```go
type DBs struct {
    Payments  *sql.DB // small, latency-critical, short queries
    Reporting *sql.DB // separate pool, ideally pointed at a read replica
    Jobs      *sql.DB // background jobs and backfills, strictly capped
}
```

This is the **bulkhead** pattern: compartments that keep a flood in one area from sinking the whole ship. Combine it with database-side protections:

- **`statement_timeout`** per role or per connection, so runaway queries are cancelled.
- **`idle_in_transaction_session_timeout`**, so a transaction left open by buggy code doesn't hold locks and a connection forever.
- Separate database roles per workload, so these limits can differ.

## Conclusion

Connection pools quietly decide how a service behaves under load:

- **Connections are expensive** to open and to hold, especially in Postgres.
- **Size pools with Little's Law:** throughput × hold time, plus headroom. The answer is usually small.
- **More connections can mean less throughput** once the database is saturated.
- **The fleet multiplies pool size;** budget connections across all instances, including at maximum autoscale.
- **Never hold a connection across an external call;** this is the most common cause of pool exhaustion.
- **Configure `database/sql` explicitly,** bound connection waits with context deadlines, and watch `WaitCount` and `WaitDuration`.
- **Use a pooling proxy** to decouple application connections from database connections, and **separate pools** to isolate workloads.

When a service is slow and nothing looks busy, check the pool first.

### What's next?

In Part 7, we'll look at changing the database underneath a running system:

**Zero-Downtime Schema Migrations**

We'll walk through expand-and-contract, safe column changes, backfills, online index creation and the locks that turn a harmless-looking `ALTER TABLE` into an outage.

---

*Further reading:*

- [HikariCP Wiki: About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [Go database/sql: DB.SetMaxOpenConns and related settings](https://pkg.go.dev/database/sql#DB.SetMaxOpenConns)
- [PgBouncer: Features and Pooling Modes](https://www.pgbouncer.org/features.html)
- [PostgreSQL Documentation: Connection Settings](https://www.postgresql.org/docs/current/runtime-config-connection.html)
