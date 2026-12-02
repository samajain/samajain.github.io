---
permalink: /about/
title: "About"
author_profile: true
excerpt: "Staff Software Engineer and Tech Lead with 12+ years building distributed backend systems."
---

I'm **Samarth Jain**, a Staff Software Engineer and Tech Lead with more than 12 years of experience designing and building distributed backend systems.

Most of my career has been spent on the parts of a system that have to keep working when traffic spikes, machines fail and networks misbehave: service architecture, data-intensive backends, concurrency, and the reliability work that keeps them running in production.

## What I do

**Architecture and technical direction.** I design systems and lead the decisions that shape them: where service boundaries go, how data is owned and partitioned, what consistency the system actually needs, and which trade-offs are worth making. I care as much about the reasoning behind a design as the design itself, and I write it down so the next engineer can follow it.

**Building for production.** I work hands-on in the code, mostly in Go, on high-throughput services where concurrency, backpressure, rate limiting and failure handling decide whether a system degrades gracefully or falls over.

**Technical leadership.** As a tech lead, I work across teams to turn ambiguous problems into clear plans, review designs, unblock delivery, and mentor engineers as they grow into larger scope.

<!--
  TODO(Samarth): uncomment and fill in 3–4 concrete, quantified highlights.
  These are the lines hiring managers remember. Lead with outcome, then scope.

## Highlights

- Led the design of [system] serving [N requests/sec / N customers], reducing [p99 latency / cost / incidents] by [X%].
- Drove the migration from [old architecture] to [new], across [N] teams with zero downtime.
- Set technical direction for [area], including [standard/platform] now used by [N] services.
- Mentored [N] engineers, [M] of whom were promoted to senior or above.
-->

## Areas of focus

- **Distributed systems:** consensus, replication, distributed transactions, partitioning
- **Backend architecture:** service design, data ownership, API design, event-driven systems
- **Concurrency and performance:** Go runtime internals, worker pools, rate limiting, profiling
- **Reliability:** failure modes, graceful degradation, observability, capacity planning

## About this site

*Engineering at Scale* is where I write long-form deep dives on how backend systems really work, and the trade-offs behind building them. Good places to start:

- **Go Concurrency in Production**, a series that runs from [the Go scheduler](/2024/understanding-the-go-scheduler/) and [worker pools](/2024/high-throughput-worker-pools-in-go/) to [the memory model](/2024/the-go-memory-model/) and [rate limiting](/2024/concurrent-rate-limiters-in-go/)
- **Distributed systems foundations:** [consensus](/2022/what-is-consensus/), [Raft](/2023/raft-consensus-protocol/) and [two-phase commit](/2023/two-phase-commit/)
- **Architecture trade-offs:** [SOA vs microservices](/2023/soa-vs-microservices/) and [vertical vs horizontal scaling](/2023/vertical-vs-horizontal-scaling/)

## Get in touch

I'm always happy to talk about distributed systems, backend architecture or engineering leadership. The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/samarthjain29) or by [email](mailto:samarth29@gmail.com). You can find my code on [GitHub](https://github.com/samajain).
