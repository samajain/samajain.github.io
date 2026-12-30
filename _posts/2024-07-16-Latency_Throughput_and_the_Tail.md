---
title: "Latency, Throughput and the Tail"
date: 2024-07-16T20:00:00-04:00
slug: latency-throughput-and-the-tail
excerpt: "Why average latency hides the problems users feel, what p99 actually measures, how utilization turns into queueing delay, and how fan-out makes rare slow requests common. With latency budgets for a payment authorization path."
categories:
  - system-design
tags:
  - system-design
  - latency
  - performance
  - payments
series: system-design-fundamentals
series_part: 3
---

{% include series.html %}

"Average latency is 40 ms" is one of the least useful sentences in engineering.

It can describe a service where every request takes 40 ms. It can also describe a service where 98% of requests take 20 ms and 2% take a full second. Those are very different systems, and only one of them has customers complaining that checkout sometimes hangs.

Latency and throughput are the two numbers people reach for first when describing performance. Both are easy to measure badly. In this post, we'll look at what they really mean, why the tail of the latency distribution matters more than the middle, and how queueing and fan-out turn small problems into big ones.

The running example is a **payment authorization path**: a merchant calls our API, we run fraud checks, call the card network, and return a result.

## 1. Latency vs Throughput

**Latency** is how long one operation takes, from the caller's point of view.

**Throughput** is how many operations the system completes per unit of time.

They are related, but not interchangeable. A system can have:

- **High throughput and high latency:** a batch job that settles a million transactions an hour, each taking minutes end to end.
- **Low throughput and low latency:** an internal admin API that answers in 5 ms but serves ten requests a minute.

Improving one can hurt the other. Batching writes improves throughput, because the database does one fsync for 100 rows instead of 100 fsyncs. But each individual row now waits for its batch to fill, so latency goes up.

When someone says "make it faster," the first question is: faster for whom? One request, or the system as a whole?

## 2. Why Averages Mislead

Latency distributions are not bell curves. They usually have a long right tail: most requests are fast, and a few are very slow.

Here are two services with the same 45 ms average:

```text
Service A: every request takes ~45 ms

Service B: 95% of requests take 20 ms
            5% of requests take 520 ms
            average = 0.95 × 20 + 0.05 × 520 = 45 ms
```

Users of Service B regularly wait half a second. Users of Service A never do. The average says they are the same.

**Percentiles** describe the distribution more honestly:

- **p50 (median):** half of requests are faster than this.
- **p95:** 95% are faster; 1 in 20 is slower.
- **p99:** 99% are faster; 1 in 100 is slower.
- **p99.9:** 1 in 1,000 is slower.

For Service B, p50 is 20 ms and p99 is 520 ms. That immediately tells you something is going on.

## 3. Why the Tail Matters

"Only 1% of requests" sounds small. It isn't, for three reasons.

**Your busiest customers see it most.** A merchant processing thousands of payments a day hits the p99 dozens of times. The customers who generate the most revenue have the worst experience.

**Users make many requests.** If a checkout flow makes 20 API calls, the chance that at least one of them is slower than p99 is:

```text
1 - 0.99^20 ≈ 18%
```

Nearly one in five checkouts includes a p99 request.

**Slow requests often mean something.** The tail is where lock contention, garbage collection pauses, cold caches, retries and overloaded dependencies show up. It is an early warning signal. The average catches up only when things are already bad.

This is why service-level objectives are usually written in percentiles: "99% of authorization requests complete within 300 ms," not "average latency below 100 ms."

## 4. Fan-out Turns the Tail into the Norm

The effect gets dramatically worse when one request fans out to many backends and has to wait for all of them.

Suppose our authorization request calls 5 internal services in parallel (fraud scoring, merchant config, customer risk, currency conversion, limits) and must wait for all of them. Each service has a p99 of 100 ms.

```text
P(all 5 respond faster than their p99) = 0.99^5 ≈ 95%
```

So about 5% of authorizations, not 1%, are slowed by at least one backend's tail.

At larger fan-out the numbers become startling:

| Parallel calls | Requests hit by at least one p99 |
|---|---|
| 1 | 1% |
| 5 | ~5% |
| 20 | ~18% |
| 100 | ~63% |

With 100 backends, **most** requests are slow, even though each individual backend is fast 99% of the time. This is the core point of Dean and Barroso's paper *The Tail at Scale*: in a fan-out system, the overall latency is set by the slowest component, and the tail of each component becomes the median of the whole.

What helps:

- **Reduce fan-out.** Combine calls, cache rarely changing data like merchant config, or move work off the critical path.
- **Make non-essential calls optional.** If currency conversion is slow, can we use a recently cached rate rather than wait?
- **Set per-call timeouts based on the latency budget,** not on default library values.
- **Hedge requests** for idempotent reads: if a response hasn't arrived by the p95 mark, send a second request to another replica and take whichever comes back first.

A minimal hedged read in Go:

```go
func hedgedGet(
    ctx context.Context,
    replicas []string,
    hedgeAfter time.Duration,
    get func(context.Context, string) (Result, error),
) (Result, error) {
    ctx, cancel := context.WithCancel(ctx)
    defer cancel()

    type reply struct {
        res Result
        err error
    }

    // Buffered so that the losing request never blocks on send.
    results := make(chan reply, len(replicas))

    launch := func(addr string) {
        go func() {
            res, err := get(ctx, addr)
            results <- reply{res, err}
        }()
    }

    launch(replicas[0])
    sent := 1

    timer := time.NewTimer(hedgeAfter)
    defer timer.Stop()

    var lastErr error
    received := 0

    for received < sent {
        select {
        case <-timer.C:
            if sent < len(replicas) {
                launch(replicas[sent])
                sent++
            }

        case r := <-results:
            received++
            if r.err == nil {
                return r.res, nil
            }
            lastErr = r.err

        case <-ctx.Done():
            return Result{}, ctx.Err()
        }
    }

    return Result{}, lastErr
}
```

Hedging is only safe for operations without side effects. **Never hedge a payment authorization.** Sending the same charge twice to two places is exactly the double-charge problem we want to avoid. Hedging also adds load, so it is usually capped, for example to no more than 5% extra requests.

## 5. Utilization and Queueing

The other major source of tail latency is queueing. When requests arrive faster than they can be served, they wait. And the relationship between utilization and waiting time is not linear.

In the simplest queueing model (M/M/1: random arrivals, one server), the average time in the system is:

```text
W = S / (1 - ρ)

S = service time
ρ = utilization (arrival rate / service rate)
```

With a 10 ms service time:

| Utilization | Average time in system |
|---|---|
| 50% | 20 ms |
| 70% | 33 ms |
| 80% | 50 ms |
| 90% | 100 ms |
| 95% | 200 ms |
| 99% | 1,000 ms |

Going from 50% to 90% utilization multiplies latency by five. Going from 90% to 99% multiplies it by ten again. Real systems with multiple servers are more forgiving than this single-server model, but the shape of the curve is the same: **near saturation, latency grows explosively.**

This has practical consequences:

- Running a service "efficiently" at 90% CPU means running it with no room for a burst.
- A small increase in traffic or a small slowdown in a dependency pushes a busy system over the knee of the curve.
- Throughput graphs look fine right up until latency falls off a cliff.

Capacity planning is about staying on the flat part of the curve during peaks, not about averages.

## 6. Throughput Is Bounded by the Bottleneck

A request path is a pipeline. Its maximum throughput is the throughput of its slowest stage.

For our authorization path:

```text
API servers:          20,000 req/s capacity
Fraud service:        12,000 req/s
Database (writes):     8,000 req/s
Card network gateway:  5,000 concurrent connections
```

If each network call takes 400 ms, the gateway's 5,000 connections support:

```text
5,000 / 0.4 s = 12,500 authorizations/sec
```

The database is the bottleneck at 8,000 writes per second. Adding API servers does nothing. Adding fraud capacity does nothing.

But the bottleneck can move. If the card network slows to 1.5 seconds per call during an incident:

```text
5,000 / 1.5 s ≈ 3,300 authorizations/sec
```

Now the gateway's connection pool is the bottleneck, and requests start queueing for connections. That queueing shows up as latency at the API, then as timeouts, then as retries, which add even more load. Knowing where the bottleneck is, and how it moves under failure, is a big part of designing for resilience.

## 7. Latency Budgets

A useful design practice is to start from the end-to-end target and allocate a budget to each step.

Suppose the merchant-facing target is **p99 under 800 ms** for an authorization:

| Step | Budget (p99) |
|---|---|
| TLS, load balancer, auth | 20 ms |
| Request validation, idempotency check | 15 ms |
| Fraud and risk checks (parallel) | 120 ms |
| Database write (pending charge) | 20 ms |
| Card network round trip | 500 ms |
| Database update + outbox write | 25 ms |
| Response serialization | 5 ms |
| Headroom | ~95 ms |

Budgets make trade-offs concrete:

- A new fraud check that adds 80 ms has to fit within its 120 ms allocation, or someone has to give something up.
- The card network dominates the budget and we can't control it, so its timeout matters a lot. More on that later in the series.
- Headroom is not waste. It absorbs GC pauses, retries and bad days.

Note that p99s do not add up exactly. The p99 of a sum is usually less than the sum of the p99s, because not every step is slow on the same request. Adding them gives a conservative budget, which is what you want.

## 8. Measuring Latency Correctly

Measurement mistakes can make all of this invisible.

**Don't average percentiles.** The p99 of ten servers is not the average of their p99s. Aggregate the underlying histograms, then compute the percentile.

**Use histograms, not just summaries.** Fixed-bucket histograms (as in Prometheus) let you aggregate across instances and time windows. Precomputed percentiles from each instance cannot be combined correctly.

**Measure from the client's point of view.** Server-side timing misses time spent in the load balancer, TLS handshakes and queues before your handler runs.

**Watch for coordinated omission.** Many load testing tools send the next request only after the previous one returns. When the server stalls for two seconds, the tool simply stops sending, and those two seconds show up as one slow request instead of hundreds. Real users don't wait politely. Use tools that send at a fixed rate regardless of response time.

**Look at the max.** p99.9 and max often reveal problems like GC pauses, lock convoys and connection storms that lower percentiles hide.

## Conclusion

Latency and throughput are simple ideas with subtle behaviour:

- Averages hide the slow requests that users actually notice.
- Fan-out turns rare tail latency into common latency.
- Queueing delay grows sharply as utilization approaches 100%.
- Throughput is set by the bottleneck, and the bottleneck moves when dependencies slow down.
- Latency budgets make performance a design decision rather than an afterthought.

In a payments system, the tail isn't just a UX issue. Slow requests trigger client timeouts, timeouts trigger retries, and retries against a non-idempotent API create duplicate charges. Understanding the tail is the first step toward handling those failures well.

### What's next?

In Part 4, we'll look at the component that decides where each request goes:

**Load Balancing: L4, L7 and the Algorithms Behind Them**

We'll compare load-balancing layers and algorithms, look at health checks and connection draining, and see why "least connections" and "power of two choices" often beat round robin.

---

*Further reading:*

- [Jeffrey Dean and Luiz André Barroso: The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [Gil Tene: How NOT to Measure Latency](https://www.infoq.com/presentations/latency-response-time/)
- [Prometheus: Histograms and Summaries](https://prometheus.io/docs/practices/histograms/)
- [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
