---
name: distributed-concepts
description: Core distributed systems concepts reference — CAP theorem, hashing, replication, caching and more
---

# Distributed Systems Concepts Reference

## CAP THEOREM
A distributed system can only guarantee 2 of these 3 at any time:
- **C**onsistency — every read gets the most recent write
- **A**vailability — every request gets a response (not guaranteed to be latest)
- **P**artition Tolerance — system works even if network splits

**In practice:** Partition tolerance is non-negotiable in real distributed systems.
So the real choice is: **CP vs AP**.

| Choose CP | Choose AP |
|-----------|-----------|
| Banking, payments | Shopping cart, social feeds |
| Strong consistency needed | High availability needed |
| HBase, Zookeeper | Cassandra, DynamoDB, CouchDB |

---

## RATE LIMITING ALGORITHMS

### Token Bucket
- Bucket holds max N tokens. Tokens added at rate R per second.
- Each request consumes 1 token. If empty, request is rejected.
- **Pros:** Allows bursting (spend saved tokens). Simple.
- **Cons:** Race condition if not atomic.
- **Use:** Most API rate limiting

### Sliding Window Log
- Keep timestamp log of all requests in last N seconds.
- Count entries in window. If > limit, reject.
- **Pros:** Very accurate.
- **Cons:** High memory (stores every timestamp).

### Fixed Window Counter
- Divide time into fixed windows (e.g. per minute). Count requests per window.
- **Pros:** Simple, low memory.
- **Cons:** Boundary problem — 2x traffic allowed at window edges.

### Sliding Window Counter
- Hybrid: combine fixed window + rolling calculation.
- **Formula:** count = current_window_count + (previous_window_count × overlap%)
- **Best balance:** accuracy + memory efficiency. Used in production.

**Distributed Rate Limiting:** Use Redis with atomic Lua scripts to avoid race conditions across servers.

---

## CONSISTENT HASHING

### The Problem
Simple modulo hashing: `server = hash(key) % N`
When you add/remove a server, N changes → almost all keys remap → massive cache misses.

### The Solution — Hash Ring
- Map servers AND keys onto a circular ring (0 to 2^32)
- Each key is assigned to the first server clockwise on the ring
- Add/remove a server → only keys between it and previous server remap
- **Result:** Only K/N keys remap when adding/removing (K = keys, N = servers)

### Virtual Nodes
- Problem: Without virtual nodes, servers get uneven distribution
- Solution: Each physical server gets V virtual nodes on the ring
- More virtual nodes = better distribution
- **Used in:** Cassandra, DynamoDB, CDNs, load balancers

---

## REPLICATION STRATEGIES

### Single-Leader (Master-Slave)
- All writes go to leader. Leader replicates to followers.
- Reads can go to followers (eventual consistency).
- **Pros:** Simple, no write conflicts.
- **Cons:** Leader is bottleneck. Failover complexity.
- **Used in:** PostgreSQL, MySQL

### Multi-Leader
- Multiple leaders accept writes. Leaders sync with each other.
- **Pros:** Better write availability. Works across data centers.
- **Cons:** Write conflicts need resolution.
- **Used in:** CouchDB, multi-region setups

### Leaderless (Quorum)
- Any node accepts writes. Uses quorum (W + R > N).
- W = write quorum, R = read quorum, N = total replicas.
- **Pros:** High availability, no single point of failure.
- **Cons:** Conflict resolution needed (last write wins, vector clocks).
- **Used in:** Cassandra, DynamoDB

---

## CACHING STRATEGIES

### Cache Aside (Lazy Loading)
- App checks cache first. On miss: load from DB, populate cache.
- **Pros:** Only cache what's needed.
- **Cons:** Cache miss penalty. Stale data possible.
- **Use:** Most common pattern.

### Write Through
- Write to cache AND DB at the same time.
- **Pros:** Cache always fresh.
- **Cons:** Write latency higher. Cache fills with unread data.

### Write Behind (Write Back)
- Write to cache only. Async write to DB later.
- **Pros:** Very fast writes.
- **Cons:** Data loss risk if cache crashes before DB write.

### Cache Eviction Policies
- **LRU** (Least Recently Used) — evict what hasn't been used recently
- **LFU** (Least Frequently Used) — evict least accessed
- **TTL** (Time To Live) — expire after set time

---

## MESSAGE QUEUES & PUB-SUB

### Message Queue (Point-to-Point)
- Producer sends to queue. One consumer processes each message.
- **Use:** Task queues, job processing, order processing.
- **Examples:** RabbitMQ, AWS SQS

### Pub-Sub (Publish-Subscribe)
- Publisher sends to topic. Multiple subscribers receive it.
- **Use:** Notifications, event streaming, fan-out.
- **Examples:** Kafka, Google Pub/Sub, AWS SNS

### Fan-out Problem
When a celebrity posts (10M followers), you can't write to 10M feeds instantly.
- **Fan-out on write:** Pre-compute feed on post. Fast reads, slow writes.
- **Fan-out on read:** Compute feed on read. Fast writes, slow reads.
- **Hybrid:** Fan-out on write for normal users, fan-out on read for celebrities.

### Kafka Key Concepts
- **Topic:** Category of messages
- **Partition:** Topic split across nodes (parallelism)
- **Consumer Group:** Set of consumers sharing partition load
- **Offset:** Position of consumer in partition (enables replay)

---

## DATABASE SHARDING

### What It Is
Splitting a large database horizontally across multiple servers (shards).
Each shard holds a subset of data.

### Sharding Strategies
- **Range-based:** shard by value range (IDs 1–1M on shard1, 1M–2M on shard2)
  - Simple but can create hotspots
- **Hash-based:** shard = hash(key) % N
  - Even distribution but adding shards requires resharding
- **Directory-based:** lookup table maps key → shard
  - Flexible but lookup table is single point of failure

### Problems Sharding Introduces
- **Cross-shard joins** become very hard — denormalize or avoid
- **Cross-shard transactions** — use distributed transactions or saga pattern
- **Hotspot shards** — one shard gets most traffic (e.g., celebrity user)
- **Resharding** — adding/removing shards moves data

---

## BLOOM FILTERS
A probabilistic data structure that answers: "Is this element in the set?"
- **False positives possible** (says yes when answer is no)
- **False negatives impossible** (never says no when answer is yes)
- **Space efficient** — much smaller than storing all elements
- **Use cases:** URL shortener (is URL already taken?), web crawler (visited URL?), spam filter

---

## UNIQUE ID GENERATION

### Requirements at scale
- Globally unique
- Sortable by time (for pagination)
- Fast generation
- Works across multiple servers without coordination

### Twitter Snowflake (64-bit ID)
```
| 41 bits timestamp | 10 bits machine ID | 12 bits sequence |
```
- Timestamp: milliseconds since custom epoch (~69 years)
- Machine ID: identifies the server (configured per machine)
- Sequence: counter within same millisecond (4096 IDs/ms/machine)

### Clock Skew Problem
If a server's clock goes backward, duplicate IDs are generated.
- Solution: Wait until clock catches up
- Solution: Use NTP + monitoring
- Solution: Use logical clocks (Lamport timestamps)

---

## LEADER ELECTION
When a cluster needs one node to act as coordinator (leader).
- **Zookeeper / etcd:** Distributed consensus systems used for election
- **Raft consensus algorithm:** Used in etcd, CockroachDB
- **Key property:** Only one leader at a time, even during failures

---

## VECTOR CLOCKS
Track causality in distributed systems — which event happened before which.
```
Node A: {A:1}
Node B receives from A: {A:1, B:1}
Node A receives from B: {A:2, B:1}
```
- If one clock dominates the other → causal order known
- If neither dominates → concurrent writes, conflict resolution needed
- **Used in:** DynamoDB, Riak for conflict detection

---

## QUICK CONCEPT SELECTOR

| System | Key Concepts to Apply |
|--------|----------------------|
| Rate Limiter | Token bucket, Redis atomic ops, sliding window |
| Consistent Hashing | Hash ring, virtual nodes |
| Key-Value Store | CAP, replication, consistent hashing, bloom filters |
| URL Shortener | Hashing, caching, sharding |
| Notification System | Pub-sub, fan-out, message queues |
| News Feed | Fan-out on write/read, caching, sharding |
| Chat System | Message queues, WebSocket, presence detection |
| Stock Exchange | Message queues, low latency, leader election |
| Payment System | ACID, distributed transactions, idempotency |
