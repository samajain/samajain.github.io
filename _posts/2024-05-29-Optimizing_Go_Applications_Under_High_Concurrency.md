---
title: "Optimizing Go Applications Under High Concurrency"
date: 2024-05-29T11:00:00-04:00
slug: optimizing-go-applications-under-high-concurrency
excerpt: "Finding the real bottleneck in a concurrent Go service: benchmarks, CPU, heap and mutex profiles, allocation patterns, lock contention, sync.Pool, and why the slowest part is often outside your Go code."
categories:
  - go
tags:
  - go
  - concurrency
  - performance
  - profiling
  - benchmarking
featured: true
series: go-concurrency
series_part: 7
---

{% include series.html %}

A Go application can handle thousands of concurrent requests and still struggle under load.

The problem is rarely the number of goroutines alone. It is more often what those goroutines compete for: CPU time, memory, locks, network connections, database capacity, or garbage collection cycles.

Optimizing a highly concurrent Go application is not about making every operation faster. It is about identifying where the system spends time, understanding what limits throughput, and reducing the cost of that bottleneck without introducing unnecessary complexity.

## 1. Start with measurement, not assumptions

Consider an API that slows down as request volume increases.

Possible causes include:

- CPU saturation from expensive computation.
- Excessive memory allocations triggering frequent garbage collection.
- Mutex contention around shared state.
- Too many goroutines waiting on a limited resource.
- Slow downstream services or database connection pools.

These problems can produce similar symptoms: higher latency and lower throughput.

Start by establishing a baseline:

```bash
go test -bench=. -benchmem ./...
```

A benchmark might look like this:

```go
func BenchmarkProcessTransaction(b *testing.B) {
    for i := 0; i < b.N; i++ {
        if err := ProcessTransaction(); err != nil {
            b.Fatal(err)
        }
    }
}
```

The benchmark reports execution time and allocations per operation.

For example:

```text
BenchmarkProcessTransaction-8
    100000    12500 ns/op    2048 B/op    24 allocs/op
```

These numbers provide a starting point. After an optimization, compare the results under the same conditions.

The goal is not to optimize code that looks expensive. It is to optimize code that measurements prove is expensive.

## 2. Use profiling to find the bottleneck

Go provides built-in profiling through `pprof`.

For a running application, expose profiling endpoints through the `net/http/pprof` package:

```go
import (
    "net/http"
    _ "net/http/pprof"
)

func startProfiler() {
    go func() {
        _ = http.ListenAndServe("localhost:6060", nil)
    }()
}
```

Keep profiling endpoints restricted to trusted local or internal access.

Capture a CPU profile:

```bash
go tool pprof http://localhost:6060/debug/pprof/profile
```

Capture a heap profile:

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
```

Inside the interactive profiler, useful commands include:

```text
top
list ProcessTransaction
web
```

Different profiles answer different questions:

| Profile | What it helps identify |
|---|---|
| CPU | Where execution time is spent |
| Heap | Which objects consume memory |
| Allocation | Where memory allocations originate |
| Mutex | Where goroutines contend for locks |
| Block | Where goroutines spend time blocked |

For high-concurrency services, CPU and heap profiles are only part of the picture. A service can have plenty of CPU capacity while most of its goroutines are waiting on a shared mutex or downstream dependency.

## 3. Reduce unnecessary allocations

Memory allocation is relatively cheap in Go, but excessive allocation creates additional work for the garbage collector.

Consider a function that constructs a new buffer for every request:

```go
func buildResponse(items []string) []byte {
    var result []byte

    for _, item := range items {
        result = append(result, []byte(item)...)
    }

    return result
}
```

The conversion and repeated growth of the result can introduce avoidable allocations.

One improvement is to preallocate capacity when the expected size is known:

```go
func buildResponse(items []string) []byte {
    size := 0

    for _, item := range items {
        size += len(item)
    }

    result := make([]byte, 0, size)

    for _, item := range items {
        result = append(result, item...)
    }

    return result
}
```

This avoids repeated growth of the destination slice and removes the intermediate byte-slice conversions.

The broader principle is to understand allocation patterns:

- Preallocate slices when the expected size is known.
- Avoid unnecessary conversions and temporary objects.
- Reuse expensive resources where ownership and concurrency rules permit.
- Avoid retaining large objects longer than necessary.

However, reducing allocations is not automatically beneficial. More complicated code can increase maintenance costs without improving application performance.

## 4. Understand mutex contention

A mutex protects shared state, but it can also become a serialization point.

Consider a shared request counter:

```go
type Counter struct {
    mu    sync.Mutex
    count int64
}

func (c *Counter) Increment() {
    c.mu.Lock()
    c.count++
    c.mu.Unlock()
}
```

This is correct, but under high concurrency every increment must acquire the same lock.

If the critical section becomes a bottleneck, an atomic counter may be more appropriate:

```go
type Counter struct {
    count atomic.Int64
}

func (c *Counter) Increment() {
    c.count.Add(1)
}
```

The atomic operation avoids explicit mutex acquisition for this simple counter.

But atomics are not a universal replacement for mutexes. They are best suited to independent atomic state transitions. When multiple fields must change consistently, a mutex often provides a clearer and safer solution.

Another option is sharding.

Instead of protecting one shared counter, distribute updates across multiple counters:

```go
type ShardedCounter struct {
    counters [16]atomic.Int64
}

func (c *ShardedCounter) Increment(shard int) {
    c.counters[shard%len(c.counters)].Add(1)
}
```

This reduces contention when updates are distributed across shards. Reading the total requires summing the counters, and the result is not necessarily a consistent point-in-time snapshot.

For more complex contention problems, enable mutex profiling:

```go
runtime.SetMutexProfileFraction(1)
```

Then capture the profile:

```bash
go tool pprof http://localhost:6060/debug/pprof/mutex
```

This helps identify locks that consume significant time across the application.

## 5. Use `sync.Pool` carefully

`sync.Pool` can reduce allocation pressure by reusing temporary objects.

For example, a service that repeatedly builds JSON responses may benefit from reusing buffers:

```go
var bufferPool = sync.Pool{
    New: func() any {
        return new(bytes.Buffer)
    },
}

func buildJSON(data any) ([]byte, error) {
    buf := bufferPool.Get().(*bytes.Buffer)
    buf.Reset()

    defer bufferPool.Put(buf)

    if err := json.NewEncoder(buf).Encode(data); err != nil {
        return nil, err
    }

    return bytes.Clone(buf.Bytes()), nil
}
```

The clone is important: returning `buf.Bytes()` directly would expose memory that gets reused when the buffer returns to the pool.

There are important limitations:

- The garbage collector may discard pooled objects at any time.
- A pool does not guarantee object retention.
- Large objects can increase memory pressure.
- It should not be used for durable resource management or correctness.

Use `sync.Pool` only after profiling demonstrates that temporary object allocation is a meaningful cost.

## 6. Optimize the entire request path

A common mistake is to focus exclusively on application code.

Imagine a payment API that processes 2,000 requests per second. Its Go handlers may execute quickly, but the database connection pool only allows 50 concurrent connections.

The application can create more goroutines, but that does not increase database capacity. It may simply create more waiting goroutines and increase tail latency.

The same applies to:

- HTTP connection pools.
- External API rate limits.
- Message broker throughput.
- CPU-intensive serialization.
- Shared caches.
- Lock-protected in-memory registries.

A useful way to reason about performance is to follow a request through the complete system:

```text
Incoming Request
       |
       v
   Go Handler
       |
       v
 Business Logic
       |
       v
 External Dependency
       |
       v
 Database / Network
       |
       v
   Response
```

Measure latency at each boundary. Otherwise, it is easy to spend days optimizing a Go function when the actual bottleneck is a downstream database.

## 7. Benchmark under realistic concurrency

A single-threaded benchmark does not necessarily reveal how code behaves under concurrent load.

Go benchmarks support parallel execution:

```go
func BenchmarkConcurrentProcessing(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            ProcessTransaction()
        }
    })
}
```

Run it with different concurrency levels:

```bash
go test -bench=BenchmarkConcurrentProcessing \
    -benchmem -cpu=1,2,4,8 ./...
```

Compare:

- Throughput.
- Latency.
- Allocations per operation.
- CPU utilization.
- Lock contention.

A function that performs well with one goroutine may degrade significantly when many goroutines compete for the same resource.

Also remember that microbenchmarks cannot reproduce every production condition. Use load tests to validate the behaviour of the complete service, including downstream dependencies and realistic traffic patterns.

## 8. A practical optimization workflow

A disciplined optimization process looks like this:

1. Establish a baseline with benchmarks and production metrics.
2. Identify the bottleneck using CPU, heap, mutex, and block profiles.
3. Form a hypothesis about the source of the cost.
4. Change one thing at a time.
5. Benchmark the change against the original implementation.
6. Run concurrency and race tests to validate correctness.
7. Test under realistic load before deploying.
8. Monitor latency, throughput, memory, and error rates after deployment.

Useful commands to keep close:

```bash
# Benchmarks
go test -bench=. -benchmem ./...

# Race detector
go test -race ./...

# CPU profiling
go test -bench=. -cpuprofile=cpu.out ./...

# Memory profiling
go test -bench=. -memprofile=mem.out ./...

# Inspect CPU profile
go tool pprof cpu.out

# Inspect memory profile
go tool pprof mem.out
```

## Conclusion

High-concurrency performance is a systems problem, not just a Go problem.

Goroutines and channels make concurrent programming accessible, but they do not eliminate contention, allocation costs, garbage collection, or downstream bottlenecks.

The strongest optimization is often not a clever language feature. It is identifying the actual constraint, understanding why it exists, and changing the design to remove it.

In production systems, performance engineering is a continuous feedback loop:

**Measure → Profile → Hypothesize → Optimize → Validate.**

That discipline is what separates code that merely works under concurrency from systems that remain efficient as traffic grows.

### What's next?

In Part 8, we'll bring the series together:

**Building Resilient Event-Driven Systems with Go**

We'll combine concurrency, backpressure, cancellation, reliability, and failure handling to explore how to build event-driven systems that remain dependable under real production workloads.

---

*Further reading:*

- [Go Blog: Profiling Go Programs](https://go.dev/blog/pprof)
- [Go Diagnostics](https://go.dev/doc/diagnostics)
- [A Guide to the Go Garbage Collector](https://go.dev/doc/gc-guide)
- [testing Package: Benchmarks](https://pkg.go.dev/testing#hdr-Benchmarks)
- [sync.Pool](https://pkg.go.dev/sync#Pool)
