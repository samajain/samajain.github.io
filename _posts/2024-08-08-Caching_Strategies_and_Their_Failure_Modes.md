---
title: "Caching Strategies and Their Failure Modes"
date: 2024-08-08T18:45:00-04:00
slug: caching-strategies-and-failure-modes
excerpt: "Cache-aside, read-through, write-through and write-back compared, plus the parts that cause incidents: invalidation races, stampedes, hot keys, cold starts and caches that become load-bearing. And what you should never cache in a system that moves money."
categories:
  - system-design
tags:
  - system-design
  - caching
  - redis
  - databases
series: system-design-fundamentals
series_part: 5
---

{% include series.html %}

Caching is the most effective performance tool most teams have, and one of the most common sources of subtle bugs.

The appeal is obvious. A database query that takes 15 ms becomes a cache lookup that takes 0.5 ms. A read-heavy service that needed ten database replicas needs two. Latency drops, costs drop, everyone is happy.

Then one day a customer sees yesterday's balance. Or the cache cluster restarts and the database falls over under the sudden load. Or a popular key expires and 5,000 requests hit the database at the same moment.

In this post we'll go through the main caching strategies, then spend most of the time on how caches fail, because that is where the design work is.

## 1. What a Cache Buys You, and What It Costs

A cache is a copy of data kept somewhere faster or cheaper to read than the source of truth.

It buys you:

- **Lower latency** for reads that hit the cache.
- **Less load** on the source of truth.
- **Resilience to some slowdowns**, since cached reads don't depend on the database being fast.

It costs you:

- **Staleness.** The copy can disagree with the source.
- **Complexity.** Two places now hold the data, and keeping them consistent is your problem.
- **A new failure mode.** The system's capacity now quietly depends on the cache being warm.

The question is never "should we cache?" It is "**what can tolerate being stale, and for how long?**"

## 2. Where Caches Live

Caches exist at every layer:

| Layer | Example | Typical latency |
|---|---|---|
| Client / browser | HTTP cache headers | 0 ms (no request) |
| Edge / CDN | Static assets, public API responses | ~10–30 ms |
| In-process | A Go map or LRU inside the service | ~100 ns |
| Distributed cache | Redis, Memcached | ~0.5–1 ms |
| Database | Buffer pool, query cache | Built in |

In-process caches are the fastest but each instance has its own copy, so instances can disagree with each other and every instance pays the cost of warming up. Distributed caches are shared and consistent across instances, but cost a network hop.

A common pattern combines them: a small in-process cache with a short TTL for very hot, rarely changing data (feature flags, merchant config), in front of a distributed cache for everything else.

## 3. Read Strategies

### Cache-aside (lazy loading)

The application owns the logic:

1. Look up the key in the cache.
2. On a miss, read from the database.
3. Write the result into the cache with a TTL.
4. Return it.

```go
func (s *Store) GetMerchant(ctx context.Context, id string) (Merchant, error) {
    key := "merchant:" + id

    if m, ok, err := s.cache.Get(ctx, key); err == nil && ok {
        return m, nil
    }
    // A cache error is treated like a miss: fall through to the database.

    m, err := s.db.GetMerchant(ctx, id)
    if err != nil {
        return Merchant{}, err
    }

    _ = s.cache.Set(ctx, key, m, 10*time.Minute)
    return m, nil
}
```

Cache-aside is the most common strategy because it's simple and only caches what is actually read. Its weaknesses are that every miss costs a database read plus a cache write, and nothing keeps the cache up to date when data changes, unless you add invalidation.

### Read-through

The cache itself loads data from the database on a miss. The application only talks to the cache. It is conceptually the same as cache-aside, but the loading logic lives in a library or caching layer rather than in every caller.

### Refresh-ahead

Entries that are frequently read are refreshed in the background **before** they expire. Readers almost never see a miss for hot keys. The cost is extra load refreshing entries that may not be read again.

## 4. Write Strategies

### Write-through

Every write goes to the database and the cache together. The cache always has recent data for keys that have been written.

The downside: you cache everything that is written, including data that is never read, and a write that succeeds in the database but fails in the cache leaves them inconsistent.

### Write-around

Writes go only to the database. The cache is populated on reads, usually combined with invalidating the cache entry on write. This is the most common pairing with cache-aside.

### Write-back (write-behind)

Writes go to the cache and are flushed to the database later, asynchronously. This gives very fast writes and absorbs bursts.

It also means **a cache failure can lose acknowledged writes.** Write-back is reasonable for metrics counters or view counts. For anything financial (orders, payments, ledger entries) it's almost never acceptable. If you told the customer their transfer was accepted, that fact must be durable before you say so.

## 5. Invalidation and the Classic Race

The usual approach with cache-aside is: on every write, update the database, then delete the cache key. The next read repopulates it.

This has a well-known race:

```text
Reader A                         Writer B
--------                         --------
cache miss for key
read DB → value v1
                                 update DB → v2
                                 delete cache key
write v1 into cache
```

The cache now holds `v1` while the database holds `v2`, and it will stay that way until the TTL expires. No error was logged. Nothing looks wrong.

Mitigations, roughly in order of effort:

- **Always set a TTL.** It bounds how long any inconsistency can last. A cache entry with no TTL is a bug waiting for its race.
- **Delete, don't update, on write.** Writing the new value into the cache from the writer has its own race when two writers interleave. Deleting is safer.
- **Version your values.** Store a version number or `updated_at` with each entry and refuse to overwrite a newer version with an older one. Redis can do this atomically with a small Lua script.
- **Invalidate from the change log.** Use change data capture to delete or update cache entries from the database's own stream of committed changes. Invalidation then happens after the commit, in commit order, and can't be skipped by a code path that forgot to call it.

Invalidation is hard because a cache is a distributed system with two copies of the data and no transaction spanning them. There is no perfect answer, only bounded staleness.

## 6. Stampedes

When a hot key expires, every request that needs it misses at the same moment and goes to the database. If the key is read 5,000 times per second and the database query takes 50 ms, around 250 identical queries can be in flight before the first one finishes and repopulates the cache.

This is a **cache stampede** (or thundering herd). For expensive queries, it can take down the database.

### Request coalescing

Within a single process, make concurrent misses for the same key share one load. Go's `singleflight` package does exactly this:

```go
import "golang.org/x/sync/singleflight"

type Store struct {
    cache Cache
    db    DB
    group singleflight.Group
}

func (s *Store) GetMerchant(ctx context.Context, id string) (Merchant, error) {
    key := "merchant:" + id

    if m, ok, err := s.cache.Get(ctx, key); err == nil && ok {
        return m, nil
    }

    v, err, _ := s.group.Do(key, func() (any, error) {
        m, err := s.db.GetMerchant(ctx, id)
        if err != nil {
            return nil, err
        }
        _ = s.cache.Set(ctx, key, m, 10*time.Minute)
        return m, nil
    })
    if err != nil {
        return Merchant{}, err
    }

    return v.(Merchant), nil
}
```

Now 5,000 concurrent misses on one instance produce one database query. Across 50 instances, that's 50 queries instead of thousands.

One caveat: the shared function runs with the context of whichever caller arrived first. If that caller's request is cancelled, every waiting caller gets the error. For production use, run the load with a context that is detached from any single request but has its own timeout.

### Other techniques

- **Jittered TTLs.** If you cache 10,000 keys at startup with the same 10-minute TTL, they all expire together. Add random jitter (say ±10%) so expiry spreads out.
- **Probabilistic early refresh.** Each reader has a small chance of refreshing the entry before it expires, with the probability rising as expiry approaches. Hot keys get refreshed by one reader before the herd arrives.
- **Serve stale while revalidating.** Keep serving the expired value for a short grace period while one request refreshes it in the background.
- **Distributed locks for very expensive loads.** Only the instance that acquires a short-lived lock rebuilds the value; others wait briefly or serve stale data.

## 7. Hot Keys

Some keys are far more popular than others: the most traded stock, the largest merchant, a viral product. In a distributed cache, each key lives on one shard, so a single hot key can saturate one cache node while the rest sit idle.

Options:

- **Local caching of hot keys.** A small in-process cache with a 1–5 second TTL absorbs most of the load. A quote that is a second old is fine for a watchlist screen.
- **Key replication.** Store copies under several keys (`quote:AAPL:1` through `quote:AAPL:8`) and have readers pick one at random.
- **Detect them.** Many cache systems can report hot keys. You can't fix what you can't see.

## 8. When the Cache Becomes Load-Bearing

The most dangerous cache failure is gradual. A service starts with a cache that is "just an optimization." Over time, traffic grows and the database is sized for the post-cache load. Eventually:

```text
Cache hit rate:   95%
Peak reads:       40,000/sec
Database load:    2,000/sec (the 5% misses)
Database capacity: 6,000/sec
```

Everything is fine, until the cache cluster restarts, or a deploy changes the key format, or a network partition makes the cache unreachable. Now the database receives 40,000 reads per second, more than six times its capacity. The cache was not an optimization any more. It was a critical dependency without anyone deciding it should be.

Defences:

- **Know your uncached capacity.** Measure what the database can handle without the cache, and treat the gap as a known risk.
- **Warm caches deliberately** before routing full traffic, especially after cache cluster changes or key format changes.
- **Fail gracefully.** If the cache is down, shed load or serve degraded responses instead of sending everything to the database.
- **Change key formats carefully.** Moving from `merchant:123` to `merchant:v2:123` empties the cache at once. Roll it out gradually.

## 9. What Not to Cache in a Money System

Some data should be read from the source of truth every time it informs a decision.

**Balances used to authorize a debit.** If a customer has $100 and two withdrawals of $80 each are checked against a cached balance, both may pass. The check and the debit must happen against the authoritative record, typically in a single transaction with a constraint or a row lock.

**Order and payment status on the write path.** Deciding whether to retry a charge based on a cached status of `failed` when the real status is `succeeded` causes a double charge.

**Idempotency records.** An idempotency check that consults a cache that can be evicted or stale will occasionally let a duplicate through. If the cache is used for speed, the database must still enforce uniqueness.

**Limits and risk decisions** where being wrong in one direction is costly.

What is usually fine to cache, with an appropriate TTL:

- **Display-only data.** A portfolio value on the home screen can be a few seconds old, ideally with a "last updated" timestamp.
- **Reference data.** Currency metadata, fee schedules, merchant settings, with invalidation on change.
- **Market data for display.** Quotes for a watchlist screen, not for order execution or margin checks.

A good rule: **cache data that is read to show something; read the source of truth for data that is read to decide something.**

## Conclusion

Caching strategies are easy to describe and hard to get right in production:

- Cache-aside with delete-on-write and TTLs is the sensible default.
- Write-back trades durability for speed and is rarely acceptable for financial data.
- Invalidation races are inevitable; TTLs bound them, versioning and change data capture shrink them.
- Stampedes and hot keys need deliberate handling: coalescing, jitter, local caches.
- A cache that the database can't survive without is a critical dependency and should be treated as one.

The underlying discipline is to be explicit about staleness: what can be stale, for how long, and what decision is made using it.

### What's next?

In Part 6, we'll look at what happens when a call doesn't come back at all:

**Timeouts and Retries: The Fundamentals**

We'll look at why every network call needs a timeout, how to choose one, why a timeout is not a failure, and how to retry without making things worse or charging someone twice.

---

*Further reading:*

- [Facebook: Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [Optimal Probabilistic Cache Stampede Prevention (Vattani et al.)](https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf)
- [golang.org/x/sync/singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [AWS: Caching Best Practices](https://aws.amazon.com/caching/best-practices/)
