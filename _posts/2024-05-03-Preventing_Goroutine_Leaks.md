---
title: "Preventing Goroutine Leaks in Production Systems"
date: 2024-05-03T08:00:00-04:00
slug: preventing-goroutine-leaks-in-go
excerpt: "How goroutines leak through blocked channels, missing cancellation and unmanaged background work, and how to prevent and diagnose leaks in production Go services with context, ownership rules and pprof."
categories:
  - go
tags:
  - go
  - concurrency
  - context
  - profiling
featured: true
series: go-concurrency
series_part: 6
---

{% include series.html %}

Go makes it easy to create goroutines:

```go
go processRequest(request)
```

But creating a goroutine is only half the responsibility. We also need to ensure that it eventually terminates.

A goroutine that is no longer useful but remains blocked or running is a goroutine leak.

Unlike a traditional memory leak, a goroutine leak isn't necessarily caused by allocating memory and losing references. The goroutine itself remains active, retaining its stack and potentially references to other objects.

A single leaked goroutine might not cause noticeable problems. Thousands of them can gradually increase memory consumption, scheduling overhead, and resource pressure.

In long-running backend services, these leaks can be particularly difficult to diagnose because the application may continue functioning normally while its resource consumption grows.

In this article, we'll explore common causes of goroutine leaks, how to prevent them, and how to diagnose them in production.

## 1. Understanding goroutine leaks

A goroutine leak occurs when a goroutine continues to exist even though the application no longer needs it, typically because it cannot reach its termination condition.

Common causes include:

- Sending to a channel that no longer has a receiver.
- Waiting indefinitely for a channel receive.
- Blocking on a network or database operation without a timeout.
- Forgetting to propagate cancellation.
- Starting background goroutines without managing their lifecycle.
- Waiting on a `WaitGroup` that can never complete.

Consider this example:

```go
func process() {
    results := make(chan int)

    go func() {
        results <- expensiveOperation()
    }()

    result := <-results
    fmt.Println(result)
}
```

This example works as long as the receiver remains available.

But imagine the caller is changed so that it no longer receives the result. The worker eventually blocks forever on the channel send.

The goroutine has no way to determine that its result is no longer needed.

The problem isn't the channel itself. It's the absence of a cancellation or termination path.

## 2. Blocked channel operations

Channels are one of the most common sources of goroutine leaks.

Consider a producer-consumer pipeline:

```go
func producer() <-chan int {
    output := make(chan int)

    go func() {
        for i := 0; i < 100; i++ {
            output <- i
        }

        close(output)
    }()

    return output
}
```

Now imagine the consumer only needs the first three values:

```go
func main() {
    values := producer()

    for i := 0; i < 3; i++ {
        fmt.Println(<-values)
    }
}
```

The producer sends three values successfully.

On the fourth iteration, it blocks because nobody is receiving from the channel anymore.

The producer goroutine remains blocked indefinitely.

This is a classic goroutine leak.

The important principle is that **every blocking channel operation needs a lifecycle strategy**.

That doesn't mean every channel needs a context. It means the design must account for what happens when the receiver disappears, the producer stops, or the application shuts down.

## 3. Using context cancellation

Go's `context.Context` provides a standard mechanism for propagating cancellation across goroutines.

We can modify the producer to listen for cancellation:

```go
func producer(ctx context.Context) <-chan int {
    output := make(chan int)

    go func() {
        defer close(output)

        for i := 0; i < 100; i++ {
            select {
            case <-ctx.Done():
                return

            case output <- i:
            }
        }
    }()

    return output
}
```

The consumer can now stop processing when it no longer needs additional values:

```go
func main() {
    ctx, cancel := context.WithCancel(
        context.Background(),
    )
    defer cancel()

    values := producer(ctx)

    for i := 0; i < 3; i++ {
        fmt.Println(<-values)
    }
}
```

When `main` returns, `cancel()` is called. The producer observes cancellation and exits instead of remaining blocked on the send.

There is an important detail here: cancellation is cooperative.

Calling `cancel()` doesn't forcibly terminate the goroutine. The goroutine must observe the context and return.

This is why context propagation needs to be designed into the entire call chain, including network requests, database operations, and nested goroutines.

## 4. Managing goroutine ownership

One of the most useful ways to prevent goroutine leaks is to establish clear ownership.

For every goroutine, ask:

- Who starts it?
- Who is responsible for stopping it?
- What condition causes it to exit?
- How does the owner know it has terminated?

Consider a background worker:

```go
func startWorker(
    ctx context.Context,
    jobs <-chan Job,
) {
    go func() {
        for {
            select {
            case <-ctx.Done():
                return

            case job, ok := <-jobs:
                if !ok {
                    return
                }

                process(job)
            }
        }
    }()
}
```

This worker has two explicit termination conditions:

1. Its context is canceled.
2. Its input channel is closed.

However, the caller doesn't know when the worker has actually terminated.

For a long-running service, it is often useful to expose that lifecycle through a `WaitGroup`:

```go
func startWorker(
    ctx context.Context,
    jobs <-chan Job,
    wg *sync.WaitGroup,
) {
    wg.Add(1)

    go func() {
        defer wg.Done()

        for {
            select {
            case <-ctx.Done():
                return

            case job, ok := <-jobs:
                if !ok {
                    return
                }

                process(job)
            }
        }
    }()
}
```

The application can now coordinate shutdown:

```go
var wg sync.WaitGroup

ctx, cancel := context.WithCancel(
    context.Background(),
)

jobs := make(chan Job)

startWorker(ctx, jobs, &wg)

// Application shutdown.
cancel()
wg.Wait()
```

This example demonstrates the lifecycle, but a production service must also coordinate the producer and channel owner. The sender should stop before the channel is closed, and the owner must avoid closing a channel while another goroutine can still send to it.

A `WaitGroup` tells us when goroutines have finished. It doesn't automatically cancel them or make channel ownership safe.

## 5. The hidden problem with background goroutines

A common source of leaks is starting goroutines inside HTTP handlers.

Consider:

```go
func handler(w http.ResponseWriter, r *http.Request) {
    go func() {
        processRequest(r.Context())
    }()

    w.WriteHeader(http.StatusAccepted)
}
```

This looks reasonable if we want to process something asynchronously.

But there is a subtle problem.

The request context is canceled when the client disconnects, the request is canceled, or the handler returns.

The background operation may therefore be canceled almost immediately after the response is sent.

Simply launching a goroutine doesn't turn request-scoped work into a durable background job.

There are two different requirements:

**Request-scoped work**

If the operation should stop when the request ends, propagate `r.Context()` and ensure all blocking operations respect cancellation.

**Independent background work**

If the operation must continue after the response is returned, transfer the work to a service-owned worker pool or durable queue.

For example:

```go
type Job struct {
    ID int
}

type Service struct {
    jobs chan Job
}

func (s *Service) Handler(
    w http.ResponseWriter,
    r *http.Request,
) {
    job := Job{ID: 123}

    select {
    case s.jobs <- job:
        w.WriteHeader(http.StatusAccepted)

    default:
        http.Error(
            w,
            "service overloaded",
            http.StatusServiceUnavailable,
        )
    }
}
```

The handler submits work to a bounded queue rather than creating an unmanaged goroutine.

The service-owned workers can process jobs independently of the HTTP request lifecycle.

For work that must survive process restarts, an in-memory channel is insufficient. A durable queue is needed.

## 6. Timeouts: preventing indefinite blocking

Another common cause of leaked goroutines is waiting indefinitely for external dependencies.

Consider an HTTP request without a timeout:

```go
resp, err := http.Get(
    "https://api.example.com/data",
)
```

If the remote service becomes unresponsive, the operation may take longer than expected.

A better approach is to use a request context with a deadline:

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()

req, err := http.NewRequestWithContext(
    ctx,
    http.MethodGet,
    "https://api.example.com/data",
    nil,
)
if err != nil {
    return err
}

resp, err := http.DefaultClient.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()
```

The request now has a three-second deadline.

When the deadline expires, the HTTP request is canceled.

This doesn't guarantee that every external operation stops instantly. The underlying operation must support cancellation, and application code must handle the resulting error.

The same principle applies to database queries:

```go
ctx, cancel := context.WithTimeout(
    parentCtx,
    2*time.Second,
)
defer cancel()

rows, err := db.QueryContext(
    ctx,
    "SELECT id, status FROM transactions",
)
if err != nil {
    return err
}
defer rows.Close()
```

Timeouts prevent operations from waiting indefinitely, while context propagation gives the application a consistent cancellation mechanism.

## 7. Diagnosing goroutine leaks with pprof

Preventing leaks is important, but production systems also need ways to identify them.

Go provides runtime profiling through `net/http/pprof`.

Enable the profiling endpoints:

```go
import (
    "log"
    "net/http"
    _ "net/http/pprof"
)

func startProfilingServer() {
    go func() {
        err := http.ListenAndServe(
            "localhost:6060",
            nil,
        )
        if err != nil {
            log.Printf("profiling server stopped: %v", err)
        }
    }()
}
```

The goroutine profile can be accessed at:

```text
http://localhost:6060/debug/pprof/goroutine
```

To inspect the current goroutine count:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/goroutine
```

Inside the pprof interactive shell:

```text
(pprof) top
(pprof) traces
```

For a detailed stack dump, use:

```bash
curl "http://localhost:6060/debug/pprof/goroutine?debug=2"
```

This is particularly useful because goroutine stack traces reveal where goroutines are currently blocked.

For example, if hundreds of goroutines are waiting on the same channel receive or network operation, that can point toward a lifecycle problem.

The most useful signal is often not the absolute goroutine count, but its behaviour over time.

A service that normally maintains 200 goroutines but gradually grows to 20,000 without a corresponding increase in workload deserves investigation.

Profiling endpoints should be restricted to trusted environments. Avoid exposing them publicly because they can reveal internal application details and consume resources.

## 8. Tracking goroutine growth

We can also monitor the number of goroutines directly:

```go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func main() {
    ticker := time.NewTicker(5 * time.Second)
    defer ticker.Stop()

    for range ticker.C {
        fmt.Println(
            "Active goroutines:",
            runtime.NumGoroutine(),
        )
    }
}
```

`runtime.NumGoroutine()` provides a snapshot of the current number of goroutines.

It is not a leak detector by itself.

A temporary increase may be normal during traffic spikes, and a stable goroutine count doesn't guarantee that every goroutine is making useful progress.

In production, monitor goroutine count alongside:

- Request volume.
- Memory consumption.
- CPU utilization.
- Queue depth.
- Request latency.
- Worker activity.

Correlating these signals makes it easier to distinguish normal workload growth from leaked goroutines.

## 9. Production checklist

Before deploying a concurrent Go service, consider the following:

**Goroutine lifecycle**
- Every long-running goroutine has a defined owner.
- Every goroutine has an exit condition.
- Background work is managed by a service-level lifecycle.

**Cancellation**
- Context is propagated through blocking operations.
- Network and database requests have appropriate deadlines.
- Workers can respond to shutdown signals.

**Channels**
- Channel ownership and closure rules are clear.
- Producers can stop when consumers disappear.
- Queues are bounded where workload accumulation must be controlled.

**Observability**
- Goroutine count is monitored over time.
- Goroutine profiles can be captured.
- Worker queues and processing latency are observable.

**Shutdown**
- New work stops being accepted.
- In-flight work gets a defined opportunity to finish.
- Remaining workers are canceled after the shutdown deadline.

## Conclusion

Goroutines are lightweight, but they are not free.

A leaked goroutine can retain memory, hold resources, and contribute to growing operational instability.

The most effective way to prevent leaks is to treat goroutines as managed resources with explicit ownership and lifecycle rules.

Use contexts for cancellation, bounded queues for controlling work, deadlines for external operations, and profiling to understand what goroutines are doing.

Ultimately, good concurrency design isn't just about starting goroutines efficiently.

It's about ensuring that every goroutine has a reason to exist, a way to make progress, and a clear path to termination.

### What's next?

In Part 7, we'll move from lifecycle management to performance engineering:

**Optimizing Go Applications Under High Concurrency**

We'll explore CPU and memory profiling, allocation patterns, mutex contention, benchmarking, and how to identify the real bottleneck before optimizing a production Go service.

---

*Further reading:*

- [Go Blog: Pipelines and Cancellation](https://go.dev/blog/pipelines)
- [Go Blog: Profiling Go Programs](https://go.dev/blog/pprof)
- [Go Diagnostics](https://go.dev/doc/diagnostics)
- [net/http/pprof](https://pkg.go.dev/net/http/pprof)
- [Go context Package](https://pkg.go.dev/context)
