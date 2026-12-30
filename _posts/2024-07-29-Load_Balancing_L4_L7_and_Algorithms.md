---
title: "Load Balancing: L4, L7 and the Algorithms Behind Them"
date: 2024-07-29T22:10:00-04:00
slug: load-balancing-l4-l7-and-algorithms
excerpt: "What a load balancer actually decides, the difference between layer 4 and layer 7, why least-request and power-of-two-choices beat round robin, and the health-check, draining and retry settings that quietly decide whether a deploy drops payments."
categories:
  - system-design
tags:
  - system-design
  - load-balancing
  - latency
  - reliability
series: system-design-fundamentals
series_part: 4
---

{% include series.html %}

A load balancer looks like the simplest box on any architecture diagram. Traffic comes in, gets spread across servers, and that's that.

In practice, load balancers make decisions that directly shape tail latency, deploy safety and failure behaviour. A badly chosen algorithm sends traffic to the one slow instance. A missing drain timeout drops in-flight requests on every deploy. An automatic retry at the proxy turns a timed-out payment into two payments.

In this post we'll look at what load balancers do, the difference between layer 4 and layer 7, the main balancing algorithms, and the operational settings that matter most.

## 1. What a Load Balancer Decides

At its core, a load balancer answers one question for every connection or request: **which backend should handle this?**

To answer it, it needs to know:

- **Which backends exist.** From static config, DNS, or a service registry.
- **Which backends are healthy.** From health checks and observed errors.
- **How loaded each backend is.** From connection counts, in-flight requests, or latency.
- **Whether the request has affinity.** Some requests should go to a particular backend, for example because of a session or a cache.

Everything else (algorithms, health checks, stickiness) is a variation on these four inputs.

## 2. Layer 4 vs Layer 7

Load balancers are usually described by the network layer they operate at.

**Layer 4 (transport)** load balancers work with TCP or UDP connections. They see IP addresses and ports, but not HTTP requests. Once a connection is assigned to a backend, every byte on it goes to that backend.

**Layer 7 (application)** load balancers terminate the connection and understand the protocol: HTTP methods, paths, headers, gRPC methods. They can make a separate decision for every request.

| | Layer 4 | Layer 7 |
|---|---|---|
| Unit of balancing | Connection | Request |
| Sees | IPs, ports | Paths, headers, cookies, methods |
| TLS | Usually passed through | Usually terminated |
| Overhead | Very low | Higher (parsing, TLS) |
| Routing by path or header | No | Yes |
| Retries, timeouts per request | No | Yes |
| Typical examples | AWS NLB, IPVS, Maglev | Envoy, NGINX, HAProxy (HTTP mode), AWS ALB |

Many architectures use both: an L4 balancer at the edge for raw throughput and stable IPs, in front of a fleet of L7 proxies that do TLS termination, routing and per-request policy.

### The long-lived connection problem

The difference between L4 and L7 matters most with long-lived connections.

HTTP/2 and gRPC multiplex many requests over a single TCP connection. If a client opens one connection to an L4 balancer, every request on that connection goes to the same backend for as long as the connection lives. With a few high-volume clients, you get badly skewed load: some backends handle most of the traffic while new instances added by autoscaling sit idle.

Fixes include:

- Using an L7 proxy that balances individual requests across backends.
- Client-side load balancing, where the client keeps connections to many backends and picks one per request.
- Setting a maximum connection age on the server, so clients periodically reconnect and get rebalanced.

## 3. Balancing Algorithms

### Round robin

Send each request to the next backend in turn. Simple, predictable, and stateless.

Round robin works well when every request costs roughly the same and every backend is identical. It works poorly when either assumption breaks. If one backend is slower (a noisy neighbour, a long GC pause, a cold cache), round robin keeps sending it the same share of traffic, and its queue grows.

**Weighted round robin** assigns more traffic to bigger instances, which helps with mixed hardware but still ignores real-time load.

### Least connections / least requests

Send the request to the backend with the fewest active connections (L4) or in-flight requests (L7).

This adapts to slow backends automatically. A backend that is responding slowly accumulates in-flight requests, so it receives less new traffic. For workloads where request cost varies, such as a payments API where some requests trigger extra fraud checks, this is usually a large improvement over round robin.

The catch is that finding the true minimum requires up-to-date state for every backend. With many load balancer instances, each sees only its own traffic, and they can all pile onto the same "least loaded" backend at once. This is known as herd behaviour.

### Power of two choices

A remarkably effective compromise: pick **two** backends at random, and send the request to the less loaded of the two.

```go
type Backend struct {
    Addr     string
    inFlight atomic.Int64
}

func pickP2C(backends []*Backend) *Backend {
    if len(backends) == 1 {
        return backends[0]
    }

    i := rand.IntN(len(backends))
    j := rand.IntN(len(backends) - 1)
    if j >= i {
        j++ // ensure two distinct backends
    }

    a, b := backends[i], backends[j]
    if a.inFlight.Load() <= b.inFlight.Load() {
        return a
    }
    return b
}
```

The caller increments `inFlight` before sending the request and decrements it when the response arrives.

The theory behind this is surprisingly strong. With purely random choice, the most loaded server ends up with significantly more requests than average as the cluster grows. Choosing the better of just two random options reduces that imbalance dramatically. That is an exponential improvement from one extra comparison.

Power of two choices also avoids herd behaviour, because different load balancers sample different pairs. It is the default in Envoy's least-request balancer and in many client-side libraries.

### Hashing for affinity

Sometimes you want the same key to land on the same backend: a merchant's requests going to the instance that has its configuration cached, or a WebSocket session staying on one server.

Simple modulo hashing (`hash(key) % N`) breaks when N changes: adding one server remaps almost every key. **Consistent hashing** and variants like **Maglev** and **rendezvous hashing** remap only a small fraction of keys when backends come and go. We'll cover consistent hashing properly later in this series.

Affinity trades evenness for locality. A single hot key, like one very large merchant, can overload its backend no matter how good the hash is.

### Which to use

| Situation | Reasonable default |
|---|---|
| Uniform, cheap, stateless requests | Round robin |
| Variable request cost or uneven backends | Least request / power of two choices |
| Need cache or session locality | Consistent hashing, with a plan for hot keys |
| Long-lived connections (gRPC, WebSockets) | L7 or client-side balancing per request |

## 4. Health Checks

A load balancer is only as good as its view of which backends are healthy.

**Active health checks** periodically call an endpoint like `/healthz` on each backend. They catch dead processes and unreachable hosts.

**Passive health checks** (also called outlier detection) watch real traffic. If a backend returns too many 5xx errors or times out repeatedly, it is ejected from rotation for a while.

You generally want both. Active checks find backends that are down. Passive checks find backends that are up but broken.

Design the health endpoint carefully:

- **Liveness** ("is this process alive?") should be cheap and should not depend on downstream systems. If it checks the database and the database blips, every instance fails its check simultaneously, the load balancer removes them all, and a brief database hiccup becomes a full outage.
- **Readiness** ("should this instance receive traffic?") can check that the instance has finished starting, warmed its caches and connected to its dependencies.
- Most load balancers have a **panic threshold**: if too many backends look unhealthy at once, they ignore health checks and send traffic to all of them. Healthy instances overwhelmed by a spike are better than no instances.

## 5. Connection Draining and Deploys

Every deploy removes backends from rotation. How that happens determines whether in-flight requests succeed.

A safe shutdown sequence:

1. The instance is marked as not ready, so the load balancer stops sending new requests.
2. Wait long enough for the load balancer to notice. Health checks and endpoint updates are not instantaneous.
3. Let in-flight requests finish, up to a drain timeout.
4. Close idle connections, then exit.

In Go, step 3 is what `http.Server.Shutdown` does:

```go
func serve(ctx context.Context, srv *http.Server) error {
    errCh := make(chan error, 1)

    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            errCh <- err
        }
        close(errCh)
    }()

    select {
    case err := <-errCh:
        return err
    case <-ctx.Done():
    }

    // Give the load balancer time to stop routing to us.
    time.Sleep(5 * time.Second)

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
    defer cancel()

    return srv.Shutdown(shutdownCtx)
}
```

The sleep looks crude, but it covers a real gap: the process often receives its termination signal at the same moment the load balancer is told to remove it, and requests keep arriving for a few seconds.

For a payments API, dropping a request mid-flight is worse than slow. The client sees a connection reset and doesn't know if the charge happened. That is a correctness problem, not just a reliability one, which is why idempotency keys matter even on a "clean" deploy.

## 6. Retries at the Load Balancer

L7 proxies can retry failed requests on a different backend automatically. This is powerful and dangerous.

Retries are safe when the request is **idempotent**: a `GET`, or a `POST` that carries an idempotency key the server honours. They are unsafe when a retry can repeat a side effect.

Consider a charge request that reaches backend A, which calls the card network and then times out before responding. If the proxy retries on backend B without an idempotency key, the customer may be charged twice.

Sensible proxy retry rules:

- Retry automatically only on failures where the request **certainly did not reach** the application: connection refused, or a reset before any bytes were sent.
- Retry on timeouts or 5xx responses only for idempotent routes.
- Limit retries with a **retry budget** (for example, retries may not exceed 10–20% of requests), so a struggling backend doesn't receive a surge of retried traffic exactly when it is weakest.

Retries can also hide a problem. A backend failing 30% of requests can look healthy from the outside if the proxy quietly retries them. Track retry rates as a first-class metric.

## 7. Global Load Balancing

Everything so far is about spreading traffic within one location. Across regions, the tools change:

- **DNS-based balancing** returns different IP addresses based on the client's location or region health. It is simple but slow to react, because clients and resolvers cache DNS answers, sometimes ignoring short TTLs.
- **Anycast** advertises the same IP address from multiple locations, and network routing sends clients to the nearest one. It reacts faster to failures and is widely used by CDNs and edge networks.

For write-heavy financial systems, global balancing interacts with data placement. Sending a customer's request to the nearest region is only useful if that region can serve it correctly, which often means it holds that customer's data or can reach the region that does. We'll revisit this when we cover replication and multi-region design.

## Conclusion

Load balancers are not passive plumbing. They make decisions on every request that shape:

- **Tail latency**, through the algorithm. Least-request or power of two choices react to slow backends; round robin doesn't.
- **Correctness**, through retry policy. Proxy retries on non-idempotent routes can duplicate side effects.
- **Deploy safety**, through health checks and draining.
- **Even load**, through the choice of L4 or L7, especially with long-lived connections.

The defaults are rarely right for every workload. It's worth knowing what yours are.

### What's next?

In Part 5, we'll look at the most common way to take load off a system entirely:

**Caching Strategies and Their Failure Modes**

We'll compare cache-aside, write-through and write-back, look at invalidation and stampedes, and discuss what should never be cached in a system that handles money.

---

*Further reading:*

- [Envoy: Load Balancing Overview](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/overview)
- [Michael Mitzenmacher: The Power of Two Choices in Randomized Load Balancing](https://www.eecs.harvard.edu/~michaelm/postscripts/mythesis.pdf)
- [Google: Maglev, A Fast and Reliable Software Network Load Balancer](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [Go net/http: Server.Shutdown](https://pkg.go.dev/net/http#Server.Shutdown)
