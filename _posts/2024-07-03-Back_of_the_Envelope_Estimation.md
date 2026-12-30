---
title: "Back-of-the-Envelope Estimation for Engineers"
date: 2024-07-03T21:15:00-04:00
slug: back-of-the-envelope-estimation
excerpt: "Turning users and business goals into requests per second, storage, bandwidth and concurrency. The latency numbers worth memorizing, and how a few minutes of arithmetic rules out bad designs before they are built."
categories:
  - system-design
tags:
  - system-design
  - capacity-planning
  - performance
  - latency
series: system-design-fundamentals
series_part: 2
---

{% include series.html %}

Many design mistakes are arithmetic mistakes.

A team builds a service that calls a downstream API once per item in a list, without noticing that the list averages 200 items and the API takes 40 ms. A cache gets sized for "a lot of data" and turns out to need 3 TB of memory. A database gets picked for its write throughput when the workload is 95% reads.

None of these need a load test to catch. They need five minutes and a rough calculation.

Back-of-the-envelope estimation is the skill of getting the **order of magnitude** right quickly. It is not about precision. If the real answer is 4,000 requests per second, an estimate of 2,000 or 8,000 is useful. An estimate of 40 is dangerous.

In this post, we'll build that skill with a running example: **a retail brokerage app** where customers check portfolios, watch quotes and place trades.

## 1. The Numbers Worth Memorizing

You need a small set of reference numbers in your head. Exact values change with hardware, but the ratios between them have stayed remarkably stable.

**Latency, roughly:**

| Operation | Approximate time |
|---|---|
| L1 cache reference | 1 ns |
| Main memory reference | 100 ns |
| Read 1 MB sequentially from memory | ~10 µs |
| Compress 1 KB with a fast codec | ~2 µs |
| Read 4 KB randomly from SSD | ~20–100 µs |
| Round trip within a datacenter | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| Disk seek (spinning disk) | ~10 ms |
| Round trip, same continent | ~20–40 ms |
| Round trip, transatlantic | ~80–100 ms |

Three takeaways matter more than the individual numbers:

- **Memory is about 1,000x faster than an SSD random read, and an SSD is about 100x faster than a network round trip across a continent.** Every hop you add costs more than almost any computation you do.
- **A call within a datacenter costs around half a millisecond.** Ten sequential service calls cost 5 ms before any work happens.
- **Cross-region calls cost tens of milliseconds.** You cannot put one on a hot path casually, and you cannot make it faster with better code.

**Time:**

```text
1 day    = 86,400 seconds   ≈ 10^5 seconds
1 month  ≈ 2.5 million seconds
1 year   ≈ 31.5 million seconds ≈ 3 × 10^7
```

Rounding a day to 100,000 seconds makes mental division easy and is only about 15% off.

**Sizes:**

```text
1 KB = 10^3 bytes    a small JSON object
1 MB = 10^6 bytes    a photo
1 GB = 10^9 bytes    a lot of rows
1 TB = 10^12 bytes   time to think about partitioning
```

**Availability:**

| Availability | Downtime per year | Downtime per month |
|---|---|---|
| 99% | ~3.65 days | ~7.2 hours |
| 99.9% | ~8.8 hours | ~43 minutes |
| 99.99% | ~53 minutes | ~4.3 minutes |
| 99.999% | ~5 minutes | ~26 seconds |

Each extra nine is ten times harder. It is worth knowing exactly what you are signing up for.

## 2. From Users to Requests per Second

Start from something the business knows, usually users, and work down.

Assume the brokerage has:

- 10 million registered customers.
- 2 million daily active users.
- Each active user opens the app 5 times a day.
- Each session makes about 10 API calls (portfolio, positions, quotes, news).

```text
Daily requests = 2M users × 5 sessions × 10 calls = 100M requests/day
Average RPS    = 100M / 100,000 s                 ≈ 1,000 requests/sec
```

That average hides the most important fact about this workload.

## 3. Averages Lie: Model the Peak

Trading traffic is not spread evenly across 24 hours. Most activity happens during market hours, and a large share lands in the first minutes after the open, or when a stock is in the news.

Model it step by step:

```text
Market hours: 6.5 hours ≈ 23,400 seconds
Assume 80% of daily traffic happens during market hours:

80M / 23,400 s ≈ 3,400 requests/sec during market hours

Market open burst: assume 10x the market-hours average for a few minutes
3,400 × 10 ≈ 34,000 requests/sec
```

So a system that averages 1,000 requests per second must actually handle around **35,000** at the moments that matter most. Those are also the moments when customers are most upset if it fails.

This is a common pattern in financial systems:

- **Brokerages** spike at market open, close and during volatile news.
- **Payment processors** spike on Black Friday, Cyber Monday and at month-end payroll.
- **Banking apps** spike on payday mornings.

Always ask: **what is the peak-to-average ratio, and how fast does traffic ramp?** A peak that builds over an hour gives autoscaling time to react. A peak that arrives in 30 seconds does not.

## 4. Reads vs Writes

Next, split the traffic. Reads and writes scale very differently.

For the brokerage:

```text
Reads  (portfolio, quotes, history): ~97%
Writes (orders, transfers, settings): ~3%

Peak writes: 34,000 × 0.03 ≈ 1,000 writes/sec
Peak reads:  34,000 × 0.97 ≈ 33,000 reads/sec
```

This changes the design conversation:

- 1,000 order writes per second at peak is well within what a single primary database can handle, as long as each write is cheap.
- 33,000 reads per second points toward caching, read replicas, or both.
- Quotes are a special case: they are read constantly and change constantly. They probably should not come from the orders database at all.

The read/write ratio is often the single most useful number for choosing between architectures.

## 5. Storage

Estimate how much data you keep and how fast it grows.

Orders:

```text
Orders per day: assume 3M
Size per order record (with audit fields, indexes): ~1 KB
Daily growth:  3M × 1 KB = 3 GB/day
Yearly growth: 3 GB × 250 trading days ≈ 750 GB/year
Retention: financial records often must be kept for years (assume 7)
Total: ~5 TB over the retention period
```

Index overhead and replicas multiply that:

```text
Primary + 2 replicas = 3 copies
Indexes ≈ 50% overhead
Total footprint ≈ 5 TB × 1.5 × 3 ≈ 22 TB
```

That is not a problem in itself, but it does raise questions. Should old orders live in the same table as today's? Do queries on recent data stay fast as the table grows? Can you restore a backup of that size within your recovery-time objective?

## 6. Bandwidth

Bandwidth is easy to forget and occasionally decisive.

```text
Peak reads: 33,000 requests/sec
Average response size: 5 KB

33,000 × 5 KB = 165 MB/sec ≈ 1.3 Gbps outbound
```

Manageable, but not trivial. If someone adds a 50 KB field to the portfolio response, outbound bandwidth goes up tenfold. That is the kind of change that looks harmless in code review.

Streaming quotes are different again. Pushing 20 quote updates per second to 500,000 connected clients at 200 bytes each:

```text
500,000 × 20 × 200 bytes = 2 GB/sec ≈ 16 Gbps
```

That calls for a dedicated fan-out tier, batching and possibly conflation (sending only the latest price per symbol per interval), not the same servers that handle orders.

## 7. Concurrency with Little's Law

Requests per second tells you throughput. To size thread pools, connection pools and memory, you need **concurrency**: how many requests are in flight at once.

Little's Law connects them:

```text
L = λ × W

L = average number of requests in the system
λ = arrival rate (requests per second)
W = average time each request spends in the system
```

For order placement at peak:

```text
λ = 1,000 orders/sec
W = 150 ms (validation + risk checks + database write + exchange routing)

L = 1,000 × 0.15 = 150 orders in flight
```

Now consider what happens when the downstream exchange gateway slows from 50 ms to 2 seconds during a volatile open:

```text
W = 2.1 s
L = 1,000 × 2.1 = 2,100 orders in flight
```

The arrival rate did not change, but concurrency grew 14x. If the service has a pool of 200 connections or workers, it now queues or rejects requests. This is why **latency problems turn into capacity problems**, and why timeouts matter so much. We'll come back to this throughout the series.

## 8. Fan-out Multiplies Everything

Many requests are not one operation. They fan out.

Suppose loading the portfolio screen calls:

- The positions service (once).
- The quote service (once per position).
- The news service (once).

```text
Average positions per customer: 15
Calls per portfolio load: 1 + 15 + 1 = 17
Portfolio loads at peak: 10,000/sec

Downstream calls: 10,000 × 17 = 170,000 calls/sec
```

The quote service needs to handle 17 times the traffic of the screen that calls it. If the client calls quotes sequentially at 5 ms each, the screen also takes at least 75 ms. Batching quotes into one call, or running them in parallel, changes both numbers dramatically.

Fan-out is where small per-call costs turn into large system costs. Always multiply it out.

## 9. Sanity-Check Your Answer

An estimate should always end with a sanity check:

- **Does it pass the smell test?** If your estimate says a single brokerage needs 10 million requests per second, check your assumptions.
- **Which assumption matters most?** In our example, the market-open multiplier dominates everything. A small change there changes the design; a small change in response size barely matters.
- **What would change the design?** If writes were 30% instead of 3%, would you still use a single primary? Write that threshold down.

The goal is not the number itself. It is understanding which constraints are binding and how far you are from them.

## A Quick Template

When starting any design, I fill in a small table like this:

| Quantity | Estimate | Notes |
|---|---|---|
| Daily active users | 2M | |
| Average RPS | 1,000 | 100M requests/day |
| Peak RPS | 35,000 | Market open, 10x market-hours average |
| Read/write ratio | 97 / 3 | |
| Peak writes/sec | 1,000 | |
| Storage growth | 750 GB/year | Before indexes and replicas |
| Peak outbound bandwidth | 1.3 Gbps | Excluding streaming quotes |
| Concurrent requests (orders) | 150 normal, 2,000+ degraded | Little's Law |

It takes ten minutes and frames every decision that follows.

## Conclusion

Estimation is a design tool, not an interview trick. A few lines of arithmetic tell you whether you need one database or twenty, whether a cache is optional or essential, and whether a slow dependency can take down your service.

The numbers don't need to be precise. They need to be honest about peaks, fan-out and the latency of every hop.

### What's next?

In Part 3, we'll look more closely at the numbers that matter most for user experience:

**Latency, Throughput and the Tail**

We'll see why averages hide problems, what p99 actually measures, and how tail latency is amplified when a single request fans out to many services.

---

*Further reading:*

- [Latency Numbers Every Programmer Should Know (interactive)](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- [Little's Law (Wikipedia)](https://en.wikipedia.org/wiki/Little%27s_law)
- [Google SRE Book: Availability Table](https://sre.google/sre-book/availability-table/)
