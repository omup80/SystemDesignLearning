# System Design Learning Tracker — Omjit
**Started:** March 2026
**Goal:** 25 distributed systems in 3–7 months
**Approach:** Design first → Review → Implement → Test → Update tracker

---

## OVERALL PROGRESS
**Completed:** 0 / 25 systems
**Patterns Learned:** 0 / 9
**SOLID Principles:** 0 / 5
**Distributed Concepts:** 0 / 10

---

## SYSTEMS ROADMAP

> **Learning sequence is intentional — each phase builds on the previous one.**
> Complete phases in order. Within a phase, order matters too.

---

### 🟦 PHASE 1 — Foundations (Building Blocks)
*Everything else depends on these. Learn these first.*
*Concepts: Redis, distributed state, hashing, CAP theorem, replication*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 1  | Rate Limiter                    | ⏳ Remaining  | Token bucket, sliding window, Redis atomic ops | -      | -         |
| 2  | Unique ID Generator             | ⏳ Remaining  | Snowflake IDs, clock skew, distributed clocks | -       | -         |
| 3  | Consistent Hashing              | ⏳ Remaining  | Hash rings, virtual nodes, data distribution | -        | -         |
| 4  | Key-Value Store                 | ⏳ Remaining  | CAP theorem, replication, LSM trees, bloom filters | -   | -         |

---

### 🟩 PHASE 2 — Core Web Services
*Classic web-scale systems. Apply Phase 1 concepts in simpler systems.*
*Concepts: Caching, sharding, read-heavy vs write-heavy, BFS/queues*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 5  | URL Shortener                   | ⏳ Remaining  | Hashing, 301 vs 302, caching, DB sharding | -           | -         |
| 6  | Web Crawler                     | ⏳ Remaining  | BFS, distributed queues, dedup, bloom filters | -       | -         |
| 7  | Search Autocomplete             | ⏳ Remaining  | Trie, prefix search, caching, typeahead   | -           | -         |

---

### 🟨 PHASE 3 — Communication & Feed Systems
*Real-time, pub/sub, fan-out. Introduce message queues deeply.*
*Concepts: Pub/sub, fan-out, WebSocket, message ordering*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 8  | Notification System             | ⏳ Remaining  | Pub/sub, fan-out, retry, dead letter queue | -          | -         |
| 9  | Distributed Message Queue       | ⏳ Remaining  | Kafka internals, partitions, offsets, consumer groups | -  | -         |
| 10 | Chat System                     | ⏳ Remaining  | WebSocket, presence detection, message ordering | -     | -         |
| 11 | News Feed System                | ⏳ Remaining  | Fan-out on write vs read, ranking, caching | -          | -         |

---

### 🟧 PHASE 4 — Storage & Observability
*Large-scale storage systems and infrastructure monitoring.*
*Concepts: Object storage, file sync, time-series data, alerting*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 12 | S3-like Object Storage          | ⏳ Remaining  | Object storage, metadata service, chunking, replication | - | -      |
| 13 | Google Drive                    | ⏳ Remaining  | File sync, versioning, conflict resolution, delta sync | -  | -      |
| 14 | Metrics Monitoring & Alerting   | ⏳ Remaining  | Time-series DB, aggregation pipeline, alerting rules | -  | -       |

---

### 🟥 PHASE 5 — Location & Real-time Systems
*Geospatial indexing and real-time location at scale.*
*Concepts: Geohash, quad trees, real-time WebSocket at scale*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 15 | Proximity Service               | ⏳ Remaining  | Geospatial indexing, geohash, quad trees  | -           | -         |
| 16 | Nearby Friends                  | ⏳ Remaining  | Real-time location updates, WebSocket, pub/sub | -      | -         |
| 17 | Google Maps                     | ⏳ Remaining  | Routing algorithms (Dijkstra/A*), map tiles, ETA | -    | -         |

---

### 🟪 PHASE 6 — Large-Scale Media & Events
*High-throughput systems: video, ads, massive scale.*
*Concepts: CDN, transcoding, stream processing, event aggregation*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 18 | YouTube                         | ⏳ Remaining  | Video upload/streaming, CDN, transcoding, DAG | -       | -         |
| 19 | Ad Click Event Aggregation      | ⏳ Remaining  | Stream processing, Kafka, windowed aggregation | -      | -         |

---

### ⬛ PHASE 7 — Complex Transactional Systems
*Concurrency, locking, distributed transactions.*
*Concepts: ACID, optimistic/pessimistic locking, saga pattern*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 20 | Hotel Reservation System        | ⏳ Remaining  | Concurrency, distributed locking, idempotency | -       | -         |
| 21 | Distributed Email Service       | ⏳ Remaining  | SMTP, storage tiers, spam filtering, dedup | -          | -         |
| 22 | Real-time Gaming Leaderboard    | ⏳ Remaining  | Redis sorted sets, real-time ranking, sharding | -      | -         |

---

### 🔴 PHASE 8 — Financial Systems (Most Complex)
*Highest correctness requirements. Build these last.*
*Concepts: ACID, idempotency, double-entry ledger, order matching, ultra-low latency*

| #  | System                          | Status        | Key Concepts                              | GitHub Repo | Completed |
|----|---------------------------------|---------------|-------------------------------------------|-------------|-----------|
| 23 | Payment System                  | ⏳ Remaining  | ACID, idempotency, distributed transactions, saga | -   | -         |
| 24 | Digital Wallet                  | ⏳ Remaining  | Double-entry ledger, balance consistency, event sourcing | - | -      |
| 25 | Stock Exchange                  | ⏳ Remaining  | Order book, matching engine, ultra-low latency, leader election | - | -  |

---

## DESIGN PATTERNS PROGRESS

| Pattern                  | Status        | First Used In       | Key Insight                                      |
|--------------------------|---------------|---------------------|--------------------------------------------------|
| Strategy                 | ⏳ Remaining  | -                   | -                                                |
| Factory / Factory Method | ⏳ Remaining  | -                   | -                                                |
| Observer                 | ⏳ Remaining  | -                   | -                                                |
| Singleton                | ⏳ Remaining  | -                   | -                                                |
| Builder                  | ⏳ Remaining  | -                   | -                                                |
| Decorator                | ⏳ Remaining  | -                   | -                                                |
| Command                  | ⏳ Remaining  | -                   | -                                                |
| Template Method          | ⏳ Remaining  | -                   | -                                                |
| Chain of Responsibility  | ⏳ Remaining  | -                   | -                                                |

---

## SOLID PRINCIPLES PROGRESS

| Principle                  | Status        | Practiced In        | Key Insight                                      |
|----------------------------|---------------|---------------------|--------------------------------------------------|
| S — Single Responsibility  | ⏳ Remaining  | -                   | -                                                |
| O — Open/Closed            | ⏳ Remaining  | -                   | -                                                |
| L — Liskov Substitution    | ⏳ Remaining  | -                   | -                                                |
| I — Interface Segregation  | ⏳ Remaining  | -                   | -                                                |
| D — Dependency Inversion   | ⏳ Remaining  | -                   | -                                                |

---

## DISTRIBUTED SYSTEMS CONCEPTS PROGRESS

| Concept                    | Status        | Learned In          | Key Insight                                      |
|----------------------------|---------------|---------------------|--------------------------------------------------|
| CAP Theorem                | ⏳ Remaining  | -                   | -                                                |
| Consistent Hashing         | ⏳ Remaining  | -                   | -                                                |
| Rate Limiting Algorithms   | ⏳ Remaining  | -                   | -                                                |
| Replication Strategies     | ⏳ Remaining  | -                   | -                                                |
| Message Queues / Pub-Sub   | ⏳ Remaining  | -                   | -                                                |
| Caching Strategies         | ⏳ Remaining  | -                   | -                                                |
| Database Sharding          | ⏳ Remaining  | -                   | -                                                |
| Bloom Filters              | ⏳ Remaining  | -                   | -                                                |
| Leader Election            | ⏳ Remaining  | -                   | -                                                |
| Vector Clocks              | ⏳ Remaining  | -                   | -                                                |

---

## COMPLETED SYSTEMS

*(Entries added here after each system is finished)*

---
### TEMPLATE — copy this when completing a system

### {N}. {System Name} — {Date Completed}
**GitHub:** `https://github.com/omjit/{repo-name}`
**Sessions taken:** X
**Spring Boot version:** 3.x.x
**Key dependencies:** (list what was needed)

#### Architecture Summary
(brief: what are the main components and how they interact)

#### OOP & Patterns Applied
| Pattern / Principle | Where Applied | Why This Pattern |
|---------------------|---------------|------------------|
| Strategy            | -             | -                |

#### Distributed Concepts Learned
| Concept | Key Insight |
|---------|-------------|
| -       | -           |

#### Mistakes I Made & How They Were Fixed
- **Mistake:** (what went wrong)
  **Fix:** (how it was corrected)
  **Lesson:** (what to remember)

#### What I'd Do Differently
- (hindsight note)

#### Key Classes to Remember
| Class / Interface | Purpose | Why It Matters |
|-------------------|---------|----------------|
| -                 | -       | -              |

---

*(end of template)*

---

## MISTAKES LOG
*(Running log of common mistakes across all systems — good for revision)*

| Date | System | Mistake | Correct Approach |
|------|--------|---------|------------------|
| -    | -      | -       | -                |

---

## REVISION NOTES
*(Quick reference — things worth re-reading before an interview)*

- (added as we go)
