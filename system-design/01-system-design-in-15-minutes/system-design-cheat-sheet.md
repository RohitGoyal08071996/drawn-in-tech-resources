# System Design Cheat Sheet — The Complete 15-Minute Mental Map

> Companion guide to the **Drawn in Tech** (`@drawnintech`) video: *System Design Explained in 15 Minutes (Using Instagram-lite + the Human & AI Workflow)*.
> Bookmark this, drop it into Notion, or keep it open beside your AI coding assistant.

---

## Core Idea

> **AI can write code in seconds. Your real edge as an engineer is understanding how systems fit together** — setting the constraints, choosing the right tradeoffs, and steering AI with a clear blueprint.

---

## 1. Requirements & Core Theorems

### Functional vs. Non-Functional Requirements
| Type | Question It Answers | Instagram-lite Examples |
| :--- | :--- | :--- |
| **Functional (FR)** | *What* should the system do? | Upload a photo, follow users, view home feed, like/comment, search `#hashtags` |
| **Non-Functional (NFR)** | *How well* must it do it? | Availability, Reliability, Scalability, Maintainability, Fault Tolerance |

**The 5 Key NFRs:**
- **Availability:** Percentage of time the system stays reachable (`99.9%` ≈ `8.7 hrs` downtime/yr; `99.99%` ≈ `52 min`/yr).
- **Reliability:** It works *correctly* and doesn't silently lose or corrupt your data.
- **Scalability:** Handles growing traffic/data — **Vertical** (bigger machine) vs. **Horizontal** (more machines).
- **Maintainability:** Easy for engineers (and AI) to read, debug, change, and operate safely.
- **Fault Tolerance:** Keeps serving gracefully when a server, zone, or dependency dies.

### CAP Theorem & PACELC
- **CAP Theorem** *(during a **P**artition — when nodes can't talk to each other)*:
  - **CP (Consistency + Partition Tolerance):** Reject or block requests rather than return stale data *(e.g., bank balance, distributed lock)*.
  - **AP (Availability + Partition Tolerance):** Keep responding even if data is temporarily stale *(e.g., social media feed, like count)*.
- **PACELC Theorem** *(adds the normal-day case!)*:
  - If there is a **P**artition → choose **A**vailability vs. **C**onsistency.
  - **E**lse *(healthy network)* → choose **L**atency vs. **C**onsistency.

> **Don't confuse the two "C"s:** **Consistency in CAP** means *every node sees the same latest data*. **Consistency in ACID** means *database rules/constraints remain valid after a transaction*.

---

## 2. Back-of-the-Envelope Math

### 3-Tier Scale Contrast (Instagram-lite)
| Tier | Users / Load | Estimated RPS | Storage | Architecture |
| :--- | :--- | :--- | :--- | :--- |
| **MVP** | `100 users/hr` | `~0.03 RPS` | Tiny | 1 app server + 1 SQL DB |
| **At Scale** | `10M DAU` (`10:1` read/write) | `~1,200 avg RPS` · `~5,000 peak RPS` | `10M photos × 2 MB = 20 TB/day` (`~7.3 PB/yr`) | Full 4-layer architecture |
| **Viral Spike** | Global event | `1M+ RPS` read burst | Cached at edge | Multi-CDN + caching + sharding + async |

### Quick Formulas Worth Memorizing
- `Seconds in a day` ≈ `86,400` *(use `100,000` for fast mental math)*
- `Average RPS` = `Total Daily Requests / 86,400`
- `Peak RPS` ≈ `3× to 5× Average RPS`
- **Little's Law:** `Concurrency = Throughput (RPS) × Avg Latency (sec)`
  - *Example:* `5,000 RPS × 0.1 s = 500 concurrent requests`

---

## 3. Layer 1 — Traffic (Getting Requests In Safely)

| Component | Role | 1-Line Distinction / Key Tradeoff | Typical Tools |
| :--- | :--- | :--- | :--- |
| **DNS** | Turns domain names into IP addresses | Cached at multiple levels (browser/OS/ISP) → fast lookups, slower instant failover | Route 53, Cloudflare DNS |
| **CDN** | Serves static/media files from edge servers near users | Slashes latency & origin egress cost; stale media needs TTL/versioned URLs | CloudFront, Cloudflare, Fastly |
| **Rate Limiter** | Blocks abusive or runaway traffic | Protects backend from overload (common algorithm: **Token Bucket**) | Redis + Lua, Envoy, Kong |
| **API Gateway** | Single front door for API clients | Handles auth, SSL termination, request routing, throttling & versioning | AWS API GW, Kong, Apisix |
| **Reverse Proxy** | Sits in front of servers forwarding requests | Often overlaps with LBs/API Gateways (hides backend IPs, TLS, caching) | Nginx, HAProxy, Caddy |
| **Load Balancer** | Distributes traffic across healthy backend servers | **L4** (fast TCP/IP) vs. **L7** (smart HTTP/URL/header routing) | AWS NLB/ALB, HAProxy, Nginx |

### Where L4 vs. L7 Load Balancers Fit (OSI Model)
```text
 Layer 7 · Application  (HTTP, URL, Headers, Cookies)  ◄── L7 Load Balancer (ALB) / API Gateway
 Layer 6 · Presentation (TLS/SSL, Encoding)                 • Routes /upload → Upload pool
 Layer 5 · Session      (Session state)                     • Routes /feed   → Feed pool
 ────────────────────────────────────────────────────────────────────────────────────────────
 Layer 4 · Transport    (TCP/UDP, IP + Port)           ◄── L4 Load Balancer (NLB)
 Layer 3 · Network      (IP routing)                        • Forwards raw packets ultra-fast
 Layer 2 · Data Link    (MAC, Ethernet)                     • Doesn't inspect HTTP body/URL
 Layer 1 · Physical     (Wires, Fiber, Radio)
```

---

## 4. Layer 2 — Storage (Keeping & Finding Data Fast)

### SQL vs. NoSQL (and ACID vs. BASE)
| Dimension | SQL (Relational) | NoSQL |
| :--- | :--- | :--- |
| **Data Model** | Structured tables, schemas, joins | Flexible schema across 4 categories: **Document** (MongoDB), **Wide-Column** (Cassandra), **Graph** (Neo4j), **Key-Value** (DynamoDB, Redis) |
| **Consistency Style** | **ACID** (Atomicity, Consistency, Isolation, Durability) | Often **BASE** (Basically Available, Soft state, Eventual consistency) |
| **Best Fit (Instagram-lite)** | Users, follows, billing/auth | Feeds, sessions, comments, activity timelines |
| **Scaling** | Great vertical scaling; harder horizontal writes | Built for horizontal scaling across commodity nodes |

*(Note: A **Key-Value Store** like DynamoDB or Redis is one **family of NoSQL**, not a separate universe — and **Distributed Cache** typically uses an in-memory KV store sitting in front of your database for speed.)*

### Replication
- **Leader–Follower:** Writes go to the **Leader**, which copies changes to one or more **Followers**. Reads scale out across followers, and a follower can be promoted if the leader dies.
- **Tradeoff:** **Replication lag** → a user might briefly read slightly stale data right after writing (eventual consistency).

### Partitioning vs. Sharding *(They Are NOT Identical!)*
| Concept | What It Means | Lives On | Tradeoffs |
| :--- | :--- | :--- | :--- |
| **Partitioning** | General split of a DB/table into smaller pieces (**vertical** = split columns/tables; **horizontal** = split rows, e.g., by month) | **1 node** OR multiple nodes | Faster query pruning & maintenance; single-node limits still apply |
| **Sharding** | **Horizontal partitioning across *multiple* separate database nodes** (using a shard key / consistent hashing) | **Multiple nodes** (shared-nothing) | Scales writes & storage horizontally; **hard** cross-shard joins, hot shards & resharding |

> **Rule of thumb:** *Every shard is a horizontal partition, but not every partition is a shard.*

### Specialized Storage
- **Blob / Object Store** *(e.g., S3, GCS)*: Stores raw large files (2 MB photos, videos) cheaply and durably. **Never put raw images inside SQL.**
- **Distributed Search** *(e.g., Elasticsearch, OpenSearch)*: Uses an **inverted index** (`#sunset → [post12, post94]`) for fast full-text, hashtag, and username search.
- **Distributed Cache** *(e.g., Redis, Memcached)*: In-memory store keeping hot data (celebrity profiles, home feeds) sub-millisecond.

### Caching Strategies (5 Core Patterns)
| Strategy | How It Works | Best For | Tradeoff |
| :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy)** | App checks cache; on miss, reads DB & fills cache | Read-heavy apps (default pick) | First read is slow (miss); possible stale data |
| **Read-Through** | App asks cache; *cache itself* loads DB on miss | Cleaner app code, consistent reads | Cold-start penalty on first read |
| **Write-Through** | App writes cache → cache synchronously writes DB | Read-after-write consistency | Higher write latency (2 hops) |
| **Write-Back (Behind)** | App writes cache → cache flushes to DB asynchronously | Write-heavy spikes (likes/counters) | Risk of data loss if cache crashes before flush |
| **Write-Around** | App writes straight to DB, bypassing cache | Data written once, rarely read | First read afterward is always a cache miss |

### Cache Invalidation & Eviction
- **TTL (Time-to-Live):** Automatically expire keys after *N* seconds/minutes. Simple, bounded staleness.
- **Active / Explicit Invalidation:** Delete or overwrite the cache key right when the DB record updates.
- **Event-Driven / Versioned Keys:** Emit a DB change event to purge caches, or embed a version in the key (`feed:user42:v8`) so old keys are ignored.
- **Eviction Policies *(when RAM is full)*:** **LRU** (Least Recently Used — most common), **LFU** (Least Frequently Used), **FIFO** (First In, First Out).

---

## 5. Layer 3 — Communication (Decoupling Services)

- **Sync vs. Async Opener:**
  - *Synchronous:* HTTP/REST, gRPC, WebSockets — caller waits (or holds a live connection) for an immediate reply.
  - *Asynchronous:* Fire an event or job now; a worker finishes it in the background so users don't wait.

| Pattern | Fan-out Model | Instagram-lite Example | Typical Tools |
| :--- | :--- | :--- | :--- |
| **Message Queue (MQ)** | **1-to-1** (one worker consumes each job once) | Photo upload → resize/thumbnail worker pool | SQS, RabbitMQ |
| **Pub-Sub** | **1-to-Many** (every subscriber gets the event) | `photo.created` → Notifications, Feed Fan-out, Analytics | Kafka, SNS, GCP Pub/Sub |

---

## 6. Layer 4 — Operations (Keeping It Alive at Scale)

- **Sequencer (Distributed Unique ID Generator):** Generates globally unique, roughly time-sortable IDs without single-DB auto-increment collisions *(e.g., Snowflake-style IDs: timestamp + machine ID + sequence)*.
- **Counters (Distributed / Batched):** Tracks likes and views in memory/streams and flushes in batches to avoid hot-row locks on viral posts.
- **The 3 Pillars of Observability:**
  1. **Metrics / Monitoring** *(Prometheus, Grafana)* → *Is the system healthy right now?* (RPS, latency p95/p99, error rate)
  2. **Logs** *(ELK, Loki)* → *What exactly happened?* (timestamped error/event details)
  3. **Tracing** *(OpenTelemetry, Jaeger)* → *Where did **this** slow request spend its time?*

---

## 7. Complete Instagram-lite Architecture

```mermaid
flowchart LR
    U[Mobile / Web User] --> DNS[DNS]
    U --> CDN[CDN<br/>Edge Photos]
    DNS --> GW[Rate Limiter +<br/>API Gateway]
    GW --> LB[L4 / L7<br/>Load Balancer]

    LB --> UP[Upload Service]
    LB --> FD[Feed Service]
    LB --> SR[Search Service]

    UP --> SEQ[Sequencer<br/>Unique IDs]
    UP --> BLOB[(Blob Store<br/>Raw Photos)]
    UP --> SQL[(SQL DB<br/>Users & Follows)]
    UP --> MQ[[Message Queue<br/>Resize Jobs]]
    MQ --> WK[Image Workers]
    WK --> BLOB
    WK --> CDN

    UP --> PS[[Pub-Sub<br/>photo.created]]
    PS --> NOTIF[Notifications]
    PS --> FAN[Feed Fan-out]
    PS --> CNT[Counters<br/>Likes / Views]

    FD --> CACHE[(Distributed Cache<br/>Redis)]
    CACHE --> NOSQL[(NoSQL DB<br/>Feeds & Comments)]
    SR --> IDX[(Distributed Search<br/>Hashtags)]

    UP -.-> OBS[Observability:<br/>Metrics · Logs · Tracing]
    FD -.-> OBS
    WK -.-> OBS
```

---

## 8. The Human + AI 5-Step Workflow

| Step | Owner | What Happens |
| :--- | :--- | :--- |
| **1. Define Constraints** | **Human** | Lock FRs, NFRs, and back-of-the-envelope numbers *(AI can't guess your traffic or budget).* |
| **2. Spar on Architecture** | **Human + AI** | Compare layers and tradeoffs using CAP/PACELC *(never ask blindly "what's the best DB?").* |
| **3. Lock the Blueprint** | **Human** | Approve the diagram, SQL/NoSQL schema, shard key, caching strategy, API contracts, and failure modes. |
| **4. Build Code & Infra** | **AI** | Generate services, queues, rate limiters, tests, and IaC *inside* your blueprint. |
| **5. Verify Reality** | **Human** | Load test, read metrics/logs/traces, spot hot shards or N+1 queries, and iterate. |

### Copy-Paste Prompts for Your AI Tool
- **Prompt 1 (Architecture Sparring):**
  > *"I'm designing `[APP]` for `[X]` DAU (`[Y]` peak RPS, `[R:W]` read/write ratio, `[Z]` GB/day new media). Optimize for `[Availability / Consistency / Latency]` using PACELC. Compare 2 concrete architectures across Traffic, Storage (including Partitioning vs. Sharding + Caching Strategy), Communication, and Operations — and list the failure modes of each."*
- **Prompt 2 (Challenge the AI's Draft):**
  > *"Critique the architecture above like a skeptical staff engineer. Where are the single points of failure, hot shards, cache stampedes, or hidden costs at 10× traffic?"*
- **Prompt 3 (Scoped Implementation):**
  > *"Using this locked architecture and API contract `[paste contract]`, implement ONLY `[single component, e.g., Upload Service with Cache-Aside and Token Bucket rate limit]`. Do not introduce new databases or queues without asking."*

---

*Share or adapt freely · Drawn in Tech (`@drawnintech`) — Complex tech, visually simple.*
