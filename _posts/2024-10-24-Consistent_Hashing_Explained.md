---
title: "Consistent Hashing Explained"
date: 2024-10-24T20:40:00-04:00
slug: consistent-hashing-explained
excerpt: "Why hash mod N falls apart when nodes change, how the hash ring moves only a small fraction of keys, why virtual nodes are not optional, and how rendezvous hashing, jump hash and bounded loads compare. With a Go implementation."
categories:
  - system-design
tags:
  - system-design
  - distributed-systems
  - caching
  - go
series: system-design-fundamentals
series_part: 11
---

{% include series.html %}

Suppose you run a cluster of ten Redis nodes that stores idempotency records for a payments API. Each request's idempotency key is hashed to pick a node: `hash(key) mod 10`.

It works well until you add an eleventh node. Suddenly `hash(key) mod 11` sends about 90% of keys to a different node than before. Almost every idempotency lookup misses. Retried requests that should have returned a stored result look brand new. The cluster expansion that was supposed to add capacity just broke duplicate protection for every in-flight retry.

**Consistent hashing** solves this specific problem: mapping keys to nodes so that adding or removing a node moves only a small fraction of keys. It underpins distributed caches, Dynamo-style databases, and load balancers that need affinity.

In the previous post on partitioning, we solved a similar problem with a fixed number of logical shards. Consistent hashing is the other classic answer, and it's worth understanding both.

## 1. The Problem with mod N

With `hash(key) mod N`, a key's node depends on N. Change N and most keys move.

How many? When going from N to N+1 nodes, a key stays put only if `hash mod N` equals `hash mod (N+1)`, which happens for roughly 1 in N+1 keys. So about `N / (N+1)` of all keys move:

| Change | Keys that move |
|---|---|
| 4 → 5 nodes | ~80% |
| 10 → 11 nodes | ~91% |
| 100 → 101 nodes | ~99% |

The bigger the cluster, the worse it gets. For a cache, that means a near-total miss storm. For a data store, it means moving almost all data.

Ideally, adding one node to a cluster of N should move only about `1 / (N+1)` of keys: just enough to give the new node its fair share.

## 2. The Hash Ring

Consistent hashing maps both **nodes** and **keys** onto the same circular hash space, say 0 to 2³² − 1, wrapping around at the end.

```text
                     0
                     |
            Node C   ●       ● Node A
                  /             \
                 /    k1 ○       \
                |                 |
                |              ○ k2
                 \               /
                  \             /
           k3 ○    ●-----------
                  Node B
```

- Each node is placed on the ring by hashing its name or address.
- Each key is placed on the ring by hashing the key.
- A key belongs to the **first node clockwise** from its position.

When a node is **added**, it takes over only the keys between itself and the previous node counter-clockwise. Every other key stays where it was.

When a node is **removed**, its keys move to the next node clockwise. Again, nothing else moves.

On average, adding or removing a node moves `1/N` of the keys, which is exactly what we wanted.

## 3. Why Virtual Nodes Are Essential

The basic ring has two problems.

**Uneven distribution.** With only a few nodes placed at random positions, the arcs between them vary widely in size. One node might own 40% of the ring and another 10%.

**Uneven redistribution.** When a node fails, all its keys move to a single neighbour, which suddenly gets double the load.

The fix is **virtual nodes**: place each physical node on the ring many times, typically 100 to 200, by hashing names like `node-a#0`, `node-a#1`, and so on.

With many points per node:

- Arc sizes average out, so each node owns close to `1/N` of the key space.
- When a node fails, its many small arcs are spread across many different neighbours, so the extra load is shared.
- Nodes with more capacity can get more virtual nodes, giving them a proportionally larger share.

Virtual nodes aren't an optimization. Without them, consistent hashing doesn't distribute load well enough for production use.

## 4. A Go Implementation

Here's a compact consistent hash ring with virtual nodes:

```go
package ring

import (
    "hash/crc32"
    "slices"
    "strconv"
)

type Ring struct {
    replicas int               // virtual nodes per physical node
    hashes   []uint32          // sorted positions on the ring
    owners   map[uint32]string // position → physical node
}

func New(replicas int) *Ring {
    return &Ring{
        replicas: replicas,
        owners:   make(map[uint32]string),
    }
}

func (r *Ring) Add(nodes ...string) {
    for _, node := range nodes {
        for i := 0; i < r.replicas; i++ {
            h := crc32.ChecksumIEEE([]byte(node + "#" + strconv.Itoa(i)))
            r.hashes = append(r.hashes, h)
            r.owners[h] = node
        }
    }
    slices.Sort(r.hashes)
}

func (r *Ring) Remove(node string) {
    kept := r.hashes[:0]
    for _, h := range r.hashes {
        if r.owners[h] == node {
            delete(r.owners, h)
            continue
        }
        kept = append(kept, h)
    }
    r.hashes = kept
}

// Get returns the node responsible for key.
func (r *Ring) Get(key string) string {
    if len(r.hashes) == 0 {
        return ""
    }

    h := crc32.ChecksumIEEE([]byte(key))

    // First position clockwise from the key's hash.
    i, _ := slices.BinarySearch(r.hashes, h)
    if i == len(r.hashes) {
        i = 0 // wrap around
    }
    return r.owners[r.hashes[i]]
}
```

Lookups are a binary search over `N × replicas` positions: with 20 nodes and 160 virtual nodes each, that's about 12 comparisons. The ring is small enough to keep in memory on every client.

This sketch ignores hash collisions between virtual nodes and isn't safe for concurrent modification. A production version would guard the ring with a lock or swap in a new immutable ring on membership changes, and would usually use a stronger hash with better distribution, such as xxHash or a 64-bit FNV variant.

## 5. Replication on the Ring

Consistent hashing extends naturally to replication. Instead of storing a key only on the first node clockwise, store it on the **first R distinct physical nodes** clockwise.

```go
func (r *Ring) GetN(key string, n int) []string {
    if len(r.hashes) == 0 {
        return nil
    }

    h := crc32.ChecksumIEEE([]byte(key))
    i, _ := slices.BinarySearch(r.hashes, h)

    seen := make(map[string]bool)
    var nodes []string

    for j := 0; j < len(r.hashes) && len(nodes) < n; j++ {
        owner := r.owners[r.hashes[(i+j)%len(r.hashes)]]
        if !seen[owner] {
            seen[owner] = true
            nodes = append(nodes, owner)
        }
    }
    return nodes
}
```

Skipping virtual nodes that belong to an already-chosen physical node matters: otherwise all replicas of a key might end up on the same machine. Production systems also skip nodes in the same rack or availability zone, so that one failure domain can't hold every copy.

This is essentially how Amazon's Dynamo and Cassandra choose replicas for each key: the list of nodes responsible for a key is called its **preference list**.

## 6. Where Consistent Hashing Is Used

**Distributed caches.** Clients of Memcached and Redis clusters commonly use consistent hashing to choose a node, so adding a cache node only invalidates a fraction of the cache. Some systems, like Redis Cluster, instead use a fixed number of hash slots (16,384) assigned to nodes, which is closer to the logical-shard approach from the last post.

**Dynamo-style databases.** Cassandra, ScyllaDB and Riak place data and replicas on a token ring.

**Load balancers with affinity.** Envoy's ring hash and Maglev balancers send requests with the same key (a header, a user ID, a source IP) to the same backend, while minimizing remapping when backends change. Useful when backends keep per-key state, like a warm cache of a merchant's configuration.

**Sharded rate limiters and counters.** Routing all requests for a given API key to the same counter node, so limits are enforced without cross-node coordination.

## 7. Alternatives Worth Knowing

The ring is the classic approach, but not the only one.

### Rendezvous (highest random weight) hashing

For each key, compute a score for every node, `hash(key, node)`, and pick the node with the highest score.

```go
func rendezvous(key string, nodes []string) string {
    var best string
    var bestScore uint64

    for _, n := range nodes {
        h := fnv.New64a()
        h.Write([]byte(n))
        h.Write([]byte(key))
        if s := h.Sum64(); best == "" || s > bestScore {
            best, bestScore = n, s
        }
    }
    return best
}
```

It needs no ring and no virtual nodes, distributes evenly, and moves only the necessary keys when membership changes. The cost is O(N) work per lookup, which is fine for tens of nodes and less fine for thousands.

### Jump consistent hash

Google's jump hash maps a key to one of N buckets with essentially no memory and excellent balance, using a few lines of arithmetic. Its limitation is that buckets are numbered 0 to N−1 and can only be added or removed at the end, which suits sharded storage with numbered shards better than a dynamic set of named servers.

### Consistent hashing with bounded loads

Plain consistent hashing balances the **key space**, not the **load**. If one key is extremely hot, its node is overloaded no matter how evenly the ring is divided. Consistent hashing with bounded loads sets a capacity cap per node, for example 1.25× the average load. When a key's node is full, it moves to the next node clockwise with spare capacity. It keeps most of the affinity benefit while preventing any single node from being overwhelmed. Some load balancers, including HAProxy, implement this.

| Technique | Lookup cost | Memory | Balance | Notes |
|---|---|---|---|---|
| Ring + virtual nodes | O(log N·V) | O(N·V) | Good | Classic, flexible |
| Rendezvous | O(N) | O(N) | Excellent | Simple, best for small N |
| Jump hash | O(log N) | O(1) | Excellent | Numbered buckets only |
| Bounded loads | O(log N·V) + overflow | O(N·V) | Caps per-node load | Good for hot-key traffic |

## 8. What Consistent Hashing Doesn't Solve

It's easy to treat consistent hashing as a complete answer to distribution. It isn't.

- **Hot keys.** It distributes keys, not traffic. A single very popular key still lands on one node.
- **Data movement.** It minimizes how much data moves, but the moved data still has to be copied, and the copy has to be coordinated with live writes.
- **Membership agreement.** Every client needs the same view of which nodes are in the ring. If two clients disagree, they'll route the same key to different nodes. For a cache that means extra misses. For idempotency records or a data store, it can mean correctness problems. Membership usually comes from a consistent source, like a coordination service, or a gossip protocol with eventual agreement.

For the idempotency store from the introduction, consistent hashing reduces the damage of adding a node from "almost every key moves" to "one in eleven keys moves." That's a big improvement, but it isn't zero. A correct design still needs the database to enforce idempotency as the source of truth, with the cache only as an accelerator.

## Conclusion

Consistent hashing solves a narrow problem very well: mapping keys to a changing set of nodes with minimal disruption.

- `mod N` moves almost every key when N changes; consistent hashing moves about `1/N`.
- **Virtual nodes** are required for even distribution and graceful failure handling.
- **Replication** follows the ring, skipping duplicate physical nodes and failure domains.
- **Rendezvous hashing, jump hash and bounded loads** are useful alternatives with different trade-offs.
- It doesn't solve hot keys, data movement or membership agreement on its own.

### What's next?

In Part 12, we'll move from mechanics to theory:

**CAP, PACELC and What They Really Mean**

We'll look at why "pick two out of three" is misleading, what a partition actually forces you to choose, and why PACELC's latency-versus-consistency trade-off is the one you make every day.

---

*Further reading:*

- [Karger et al.: Consistent Hashing and Random Trees](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf)
- [Lamping and Veach: A Fast, Minimal Memory, Consistent Hash Algorithm (Jump Hash)](https://arxiv.org/abs/1406.2294)
- [Google Research: Consistent Hashing with Bounded Loads](https://research.google/blog/consistent-hashing-with-bounded-loads/)
- [Redis Cluster Specification: Key Distribution Model](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
