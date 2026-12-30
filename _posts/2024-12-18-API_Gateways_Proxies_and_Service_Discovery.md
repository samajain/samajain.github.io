---
title: "API Gateways, Proxies and Service Discovery"
date: 2024-12-18T21:45:00-05:00
slug: api-gateways-proxies-and-service-discovery
excerpt: "Forward and reverse proxies, what belongs in an API gateway and what doesn't, backends-for-frontends, client-side vs server-side service discovery, and service meshes. Plus why idempotency belongs in the service that owns the side effect, not at the edge."
categories:
  - system-design
tags:
  - system-design
  - api-design
  - architecture
  - microservices
series: system-design-fundamentals
series_part: 15
---

{% include series.html %}

Every request to a modern backend passes through several layers before it reaches the code that does the work. A CDN or edge network, a load balancer, an API gateway, maybe a sidecar proxy, and finally the service itself.

Each layer is an opportunity to handle a cross-cutting concern once instead of in every service: TLS, authentication, rate limiting, routing, observability. Each layer is also a place where latency accumulates, where configuration drifts, and where logic ends up that doesn't belong there.

In this final part of the series, we'll look at proxies, API gateways and service discovery: what each does, where responsibilities should live, and the trade-offs of adding layers in front of your services.

## 1. Forward and Reverse Proxies

A **proxy** is an intermediary that forwards traffic on someone's behalf. The direction matters.

A **forward proxy** acts on behalf of **clients**. Clients send requests to the proxy, which forwards them to the outside world.

```text
[Internal services] ──► [Forward proxy] ──► [Internet: card networks, banks, APIs]
```

In backend systems, forward proxies typically control **egress**: all outbound calls to third parties go through one place. That gives you a single set of IP addresses to allow-list with partners (many banks and card networks require this), a place to enforce which external hosts services may call, and central logging of outbound traffic. For a payments platform, egress control is often a compliance requirement, not just a nice-to-have.

A **reverse proxy** acts on behalf of **servers**. Clients send requests to the proxy, thinking it's the service, and the proxy forwards them to backends.

```text
[Clients] ──► [Reverse proxy] ──► [Service instances]
```

Reverse proxies terminate TLS, balance load (as we saw in the load balancing post), cache responses, compress, buffer slow clients, and hide the internal topology. NGINX, HAProxy and Envoy are common examples.

An API gateway is a specialized reverse proxy.

## 2. What an API Gateway Does

An API gateway is the front door for external API traffic. It typically handles:

| Concern | What it means at the gateway |
|---|---|
| TLS termination | Certificates managed in one place |
| Routing | `/v1/charges` → payments service, `/v1/customers` → customers service |
| Authentication | Validate API keys, OAuth tokens, signatures |
| Rate limiting and quotas | Per API key, per merchant, per endpoint |
| Request validation | Size limits, required headers, basic schema checks |
| Observability | Request IDs, access logs, latency metrics per route |
| Versioning | Routing `/v1` and `/v2`, or version headers, to the right backends |
| Protection | Blocking abusive clients, IP filtering, bot detection |

Centralizing these makes them consistent. Every endpoint gets the same authentication, the same request ID format, the same rate limit headers. Individual services don't each reimplement API key validation, with slightly different bugs.

A small Go example of gateway-style middleware in front of a reverse proxy:

```go
func gateway(backend *url.URL, limiter RateLimiter, auth Authenticator) http.Handler {
    proxy := httputil.NewSingleHostReverseProxy(backend)

    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Request ID for tracing across every hop.
        reqID := r.Header.Get("Request-Id")
        if reqID == "" {
            reqID = uuid.NewString()
            r.Header.Set("Request-Id", reqID)
        }
        w.Header().Set("Request-Id", reqID)

        merchant, err := auth.Authenticate(r)
        if err != nil {
            http.Error(w, "invalid API key", http.StatusUnauthorized)
            return
        }

        if !limiter.Allow(merchant.ID) {
            w.Header().Set("Retry-After", "1")
            http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
            return
        }

        // Reject oversized bodies before they reach a service.
        r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

        // Pass the authenticated identity downstream; never trust a
        // client-supplied version of this header.
        r.Header.Set("X-Merchant-Id", merchant.ID)

        proxy.ServeHTTP(w, r)
    })
}
```

A production gateway also strips any incoming `X-Merchant-Id` header from clients before setting its own, sets timeouts on the proxy's transport, and handles streaming, retries and errors more carefully. But the shape is the same: authenticate, limit, annotate, forward.

For rate limiting at the gateway, the techniques from the [rate limiter post](/2024/concurrent-rate-limiters-in-go/) apply directly, with one extra concern: a gateway runs on many instances, so per-merchant limits need either a shared store like Redis or an approximate split of the limit across instances.

## 3. What Doesn't Belong in the Gateway

Gateways are tempting places to put logic, because every request passes through them. That's exactly why they shouldn't hold much of it.

**Business logic.** Deciding whether a refund is allowed, computing fees, or transforming responses based on business rules belongs in the services that own those rules. Logic in the gateway is logic that every team depends on, that one team owns, and that's often deployed on a different cadence. It becomes a bottleneck for change.

**Data aggregation that grows without limit.** Simple composition, like combining two calls for a mobile screen, can live in a gateway layer or a backend-for-frontend. A gateway that orchestrates ten services with conditional logic has become a service, without being treated like one.

**Idempotency storage.** This one is subtle and important for payments. It's tempting to implement idempotency at the gateway: store the response for each idempotency key, and replay it on retries. But the gateway doesn't know when the side effect actually happened. If the gateway forwards a charge request, the service charges the card, and the response is lost between service and gateway, the gateway has no stored response. On retry, it forwards the request again, and the customer is charged twice.

Idempotency has to be enforced **in the same transaction as the side effect**, by the service that owns it. The gateway can help: require an `Idempotency-Key` header on `POST` requests, validate its format, and route consistently. But the service must record the key and the result atomically with the charge.

**Retries on non-idempotent routes.** As we saw in the load balancing and timeouts posts, an automatic retry at the gateway on a timed-out `POST` is a double charge waiting to happen.

A useful rule: **the gateway handles concerns that are the same for every request; services handle concerns that depend on what the request means.**

## 4. Backends for Frontends

Different clients need different things. A mobile app on a slow network wants one compact response per screen. A merchant's server integration wants a stable, granular REST API. An internal admin tool wants rich data and flexible filters.

The **backend-for-frontend (BFF)** pattern gives each client type its own thin API layer, owned by the team that builds that client:

```text
 [Mobile app]     [Web dashboard]     [Merchant API clients]
      |                 |                      |
 [Mobile BFF]      [Web BFF]            [Public API gateway]
       \                |                     /
        \               |                    /
         [ payments ] [ customers ] [ ledger ] [ risk ]
```

BFFs aggregate and reshape data for their client without forcing every client's needs into one general-purpose API. The trade-off is more components to run, and the risk of duplicated logic across BFFs. Keep BFFs thin: composition and formatting, not business rules.

For public APIs, especially in payments, the gateway and the public API contract deserve the most care. Merchants build on your API for years; it has to be stable, consistent and well-versioned regardless of how internal services change behind it.

## 5. Service Discovery

Behind the gateway, services call each other. In an environment where instances come and go constantly (autoscaling, deploys, failures), hardcoded addresses don't work. Services need to find each other dynamically.

**Service discovery** keeps track of which instances of each service exist and are healthy.

### Server-side discovery

The client calls a stable address, like a load balancer or a DNS name, and the infrastructure routes to a healthy instance.

```text
[Payments] ──► ledger.internal ──► [Load balancer] ──► [Ledger instances]
```

Kubernetes Services work this way: a Service has a stable virtual IP and DNS name, and traffic is routed to the healthy pods behind it.

- Simple for clients: they just use a name.
- Load balancing logic lives in infrastructure.
- An extra hop, and the balancer's view of health and load may be less precise than the client's.

### Client-side discovery

The client queries a **service registry** for the list of healthy instances, then picks one itself.

```text
[Payments] ──(lookup "ledger")──► [Registry: Consul / etcd / k8s API]
     |
     └──────────► directly to a chosen Ledger instance
```

- No extra hop; clients can use smart balancing like power of two choices, with their own latency observations.
- Every client needs discovery logic and a library, in every language you use.
- gRPC's client-side load balancing commonly works this way.

### Keeping the registry accurate

Discovery is only as good as the registry's view of reality.

- Instances register on startup and deregister on shutdown. But crashed instances don't deregister, so registries rely on **health checks** or **leases with heartbeats**: an instance stays registered only as long as it keeps renewing.
- There's always a delay between an instance dying and clients learning about it. Clients still need timeouts, retries for safe operations, and outlier detection to cope with stale entries.
- DNS-based discovery is subject to caching. Clients and resolvers can hold on to old answers longer than the TTL. Some runtimes cache DNS indefinitely by default, which has caused more than one incident.

## 6. Service Meshes

A **service mesh** moves service-to-service networking concerns out of application code and into a proxy that runs alongside every instance, usually as a sidecar.

```text
 +------------------+            +------------------+
 | Payments         |            | Ledger           |
 |  [app] ↔ [proxy] | ◄──mTLS──► | [proxy] ↔ [app]  |
 +------------------+            +------------------+
              \                         /
               [ Control plane: config, certs, policy ]
```

The mesh provides, without application changes:

- **mTLS** between services, with automatic certificate rotation.
- **Traffic policy:** timeouts, retries, circuit breaking, traffic splitting for canaries.
- **Consistent telemetry:** request metrics and traces for every hop.
- **Access policy:** which services may call which.

Istio and Linkerd are common examples, with Envoy as the most widely used data-plane proxy.

The costs are real:

- **Latency.** Every call passes through two extra proxies, typically adding around a millisecond or less per hop, which accumulates with fan-out.
- **Operational complexity.** The mesh is critical infrastructure. If the control plane misbehaves or certificates fail to rotate, everything is affected.
- **Hidden behaviour.** A retry policy configured in the mesh is invisible to the developer reading the application code. That same retry on a non-idempotent call is just as dangerous in a mesh as in a gateway.

Meshes make most sense when you have many services, multiple languages and strong security requirements, like mandatory mTLS everywhere, which is common in regulated financial environments. For a handful of services in one language, a good shared library often gets most of the benefit with less machinery.

## 7. Putting the Layers Together

A typical request path for a payments API:

```text
Merchant server
     |
     v
[Edge / CDN: DDoS protection, TLS, WAF]
     |
     v
[L4 load balancer]
     |
     v
[API gateway: auth, rate limits, request IDs, routing, validation]
     |
     v
[Payments service: idempotency, business rules, state machine]   ◄── owns side effects
     |            \
     v             v
[Ledger service]  [Egress proxy] ──► card network
```

Each layer has a clear job:

- **Edge:** absorb attacks and terminate connections close to clients.
- **Load balancer:** distribute connections.
- **Gateway:** enforce uniform policy on every request.
- **Service:** own the meaning of the request, including idempotency and correctness.
- **Egress proxy:** control and audit outbound calls to partners.

And each layer's timeouts must be consistent: outer layers wait slightly longer than inner ones, so that an inner timeout produces a clean error instead of an outer layer giving up while work continues underneath.

## Conclusion

Proxies, gateways and discovery are the connective tissue of a distributed system:

- **Forward proxies** control egress; **reverse proxies** front services.
- **API gateways** centralize uniform concerns: TLS, authentication, rate limiting, routing, request IDs.
- **Business logic and idempotency** belong in services, next to the side effects they protect.
- **BFFs** tailor APIs per client without polluting core services.
- **Service discovery** keeps clients pointed at healthy instances, but never perfectly; clients still need timeouts and safe retries.
- **Service meshes** standardize service-to-service networking, at a cost in latency and operational complexity.

---

## Closing the Series

Across fifteen parts, this series covered the fundamentals of system design: a framework for approaching problems, estimation, latency and the tail, load balancing, caching, timeouts and retries, indexing, data models, replication, partitioning, consistent hashing, CAP and PACELC, consistency models, messaging, and the layers in front of our services.

A few themes came up again and again:

- **Numbers first.** Estimation, percentiles and Little's Law turn vague requirements into constraints.
- **Failure is the design.** The happy path is easy; timeouts, partitions, failovers and retries decide the architecture.
- **Correctness is per operation.** What can be stale, what must be linearizable, and what happens when two writes collide are decisions for each feature, not for the database.
- **Money raises the stakes.** In systems that move money, "unknown" is a real state, idempotency isn't optional, and an error is almost always better than a wrong answer.

Next, I'll move from fundamentals to the day-to-day craft of building backend services: API design, idempotency keys, pagination, transactions, connection pools and zero-downtime migrations.

---

*Further reading:*

- [Sam Newman: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/)
- [Envoy Proxy: What is Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/what_is_envoy)
- [Kubernetes Documentation: Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Chris Richardson: Pattern, Client-side Service Discovery](https://microservices.io/patterns/client-side-discovery.html)
