# Caching Strategies Explained — Visual Cheat Sheet

> **Companion guide to the `@DRAWNINTECH` video:** *Caching Strategies Explained: Cache-Aside, Write-Through & More* (`8:24` visual explainer)
>
> **Previous video:** [Load Balancer Algorithms & Production Tricks (7 min)](https://youtu.be/FqE1KoP0pzc) · [Part 3 Cheat Sheet](https://github.com/RohitGoyal08071996/drawn-in-tech-resources/blob/main/system-design/03-load-balancer-algorithms/load-balancer-algorithms-cheat-sheet.md)

---

## 1. Foundations: Cache Hit vs. Cache Miss

Using one concrete API example throughout: **`GET /products/42`** returning **`product:42 → { name, price, stock }`**.

```mermaid
flowchart LR
    C["Browser / Client"] --> A["App Server"]
    A -->|"1. GET product:42"| CA["Cache (RAM)\n~1 ms (Illustrative)"]
    CA -->|"HIT: value returned"| A
    CA -.->|"MISS: key absent"| A
    A -.->|"2. Query DB (~40 ms)"| DB["Database (Disk)\n~40 ms (Illustrative)"]
    DB -.->|"3. Row + SET product:42"| A
```

| Path | What Happens | Illustrative Latency | DB Load |
| :--- | :--- | :---: | :--- |
| **Cache HIT** | Value is already in memory (`product:42`); returned directly | **`~1 ms`** | **0 queries** |
| **Cache MISS** | Key missing → App reads DB → populates cache → returns | **`~40 ms+`** | 1 query |

> *Latency numbers throughout this sheet are **illustrative** relative orders of magnitude — actual numbers depend on network hops, payload size, disk/RAM tier, and query complexity.*

---

## 2. Read Strategies

### A. Cache-Aside (Lazy Loading)
*The **App** owns both the Cache and the Database. The Cache never talks to the DB directly.*

```python
def read_product(id):
    val = cache.get(f"product:{id}")     # 1. Check cache
    if val is not None:
        return val                       # 2. HIT (~1 ms)
    val = db.query_product(id)           # 3. MISS: read DB (~40 ms)
    cache.set(f"product:{id}", val, ttl) # 4. Populate cache
    return val
```

| Beat | Summary |
| :--- | :--- |
| **1. What it does** | App checks cache first; on a miss, App queries DB and writes the result into cache. |
| **2. Step-by-step** | `GET key` → HIT returns immediately · MISS triggers `DB query` → `SET key value` → return. |
| **3. Advantage** | Only **actually requested** keys consume RAM. If the cache crashes, traffic safely falls back to the DB (no single point of failure for reads). |
| **4. Trade-off / pitfall** | **First read pays full DB latency** (cold-start miss). Cache logic lives in **every service** (`API v1`, workers, cron jobs), risking schema/TTL drift and stale reads if writes forget to invalidate. |

### B. Read-Through
*The **Cache** sits in front of the Database and loads missing keys itself via a provider/loader function.*

```python
# App only talks to the cache layer
val = cache.get(f"product:{id}")

# Inside cache provider on MISS:
def loader(key):
    row = db.query_by_key(key)
    return row
```

| Beat | Summary |
| :--- | :--- |
| **1. What it does** | App treats the cache as its single read source; the cache invokes `loader()` on a miss. |
| **2. Step-by-step** | App calls `GET product:42` → HIT returns directly · MISS runs `loader()` against DB → populates cache → returns. |
| **3. Advantage** | **Clean application code** — caching, TTLs, and loading logic live in **one central place** instead of being duplicated across services. |
| **4. Trade-off / pitfall** | **First read is still slow** (~40 ms miss). Harder to handle complex multi-table joins inside a generic loader, and the cache becomes a tighter runtime dependency (cold restarts hurt without fallback). |

---

## 3. Write Strategies

### C. Write-Through
*Every write updates the **Cache AND the Database synchronously** before sending `ACK` back to the app.*

```mermaid
flowchart LR
    A["App Server"] -->|"1. UPDATE product:42"| CA["Cache"]
    CA -->|"2. Sync write"| DB["Database"]
    DB -->|"3. DB ACK"| CA
    CA -->|"4. ACK (~41 ms total)"| A
```

| Beat | Summary |
| :--- | :--- |
| **1. What it does** | Writes pass through the cache and commit to the database synchronously in one call. |
| **2. Step-by-step** | `UPDATE key` → Cache updates RAM → Cache writes DB → DB commits → `ACK` flows back to App. |
| **3. Advantage** | **Strong consistency** between cache and DB after writes; the very next read (`GET product:42`) is an instant **`~1 ms` HIT** with fresh data. |
| **4. Trade-off / pitfall** | **Slower writes** (`~1 ms` cache + `~40 ms` DB = **`~41 ms`** illustrative). **Wastes cache RAM** on cold keys written once and never read again (pair with a TTL). |

### D. Write-Behind (Write-Back)
*App writes to the **Cache**, gets an **immediate `ACK` (~1–2 ms)**, and the cache **flushes to the Database asynchronously** in batches.*

```mermaid
flowchart LR
    A["App Server"] -->|"1. UPDATE"| CA["Cache + Write Queue"]
    CA -->|"2. Immediate ACK (~1-2 ms)"| A
    CA -.->|"3. Async batch flush (3 -> 1)"| DB["Database"]
```

| Beat | Summary |
| :--- | :--- |
| **1. What it does** | Buffers writes in cache/queue and returns `ACK` right away; flushes to DB asynchronously. |
| **2. Step-by-step** | `UPDATE` → queue in cache → immediate `ACK (~1–2 ms)` → background worker coalesces/batches writes (`3 → 1`) → flush to DB. |
| **3. Advantage** | **Blazing write latency** (`~1–2 ms` vs `~41 ms`) and **much lower DB write load** via batching/coalescing bursty updates (e.g., view counters, stock ticks). |
| **4. Trade-off / pitfall** | **Data-loss window!** If the cache node crashes *before* the queue flushes, **acknowledged writes vanish**. Mitigate with replication, append-only logs (WAL/AOF), or durable queues for critical data (avoid for payments/orders without durability). |

---

## 4. Strategy Comparison Matrix

| Strategy | Owns DB Read/Write? | Read Latency (Warm) | Write Latency (Illustrative) | Consistency | Biggest Risk |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Cache-Aside** | App | `~1 ms` (cold `~40 ms`) | DB direct | Eventual (stale if DEL skipped) | Service logic drift & cold misses |
| **Read-Through** | Cache (`loader()`) | `~1 ms` (cold `~40 ms`) | DB direct (pair w/ write) | Eventual | Tight cache dependency & rigid loader |
| **Write-Through** | Cache (sync) | `~1 ms` (fresh!) | `~41 ms` | **High** (cache = DB) | Slow writes + cold-key RAM waste |
| **Write-Behind** | Cache (async) | `~1 ms` | **`~1–2 ms`** | Eventual (lag) | **Lost ACK'd writes on crash** |

---

## 5. Keeping Data Fresh: TTL vs. Explicit Invalidation (`DEL`)

Stale data is the #1 bug in caching. Production systems **pair both mechanisms**:

| Mechanism | How It Works | Strength | Weakness |
| :--- | :--- | :--- | :--- |
| **TTL (Time-To-Live)** | Attach an expiry timer (e.g., `60 s`). Key auto-deletes when the clock hits `0`. | **Simple safety net** — stale keys self-heal even if a writer forgets to delete. | Short TTL = more DB load; long TTL = longer stale window. |
| **Explicit Invalidation (`DEL`)** | On DB update, issue `DEL product:42` so the next read pulls the fresh row. | **Immediate freshness** — no waiting for TTL to expire. | Easy to miss a code path or race a concurrent reader repopulating old data. |

> **Best practice:** Use **`DEL` on write** for fast freshness **+ a TTL safety net** on every key so orphaned/raced entries always expire.

---

## 6. Eviction Policies (When Memory Is Full): LRU vs. LFU

*Eviction ≠ Expiration:* **TTL** removes a key because it is *too old*; **Eviction** removes a key because *RAM is full*.

| Policy | Full Name | Ranks Keys By | Evicts | Watch Out For |
| :--- | :--- | :--- | :--- | :--- |
| **LRU** | Least Recently Used | **Recency** (timestamp of last read) | Longest-untouched key | A one-off scan/batch job can flush genuinely hot items out of RAM |
| **LFU** | Least Frequently Used | **Frequency** (total access count) | Lowest hit-count key | Yesterday's viral product keeps a high count and hogs RAM after hype dies *(mitigate with **count decay / aging**)* |

---

## 7. Cache Stampede (Thundering Herd) & Two Fixes

When a **hot key expires** (e.g., `product:42` TTL hits `0`) during a traffic spike, **hundreds of concurrent requests MISS simultaneously** and slam the DB with identical queries — CPU spikes to 100%.

```mermaid
flowchart LR
    subgraph Bad["Without Protection"]
        R1["100 concurrent misses"] --> DB1["100 identical DB queries\nCPU spike!"]
    end
    subgraph Good["Fix 1: Single-Flight Coalescing"]
        R2["100 concurrent misses"] --> G["Single-Flight Gate"]
        G -->|"1 leader query"| DB2["DB (1 query)"]
        DB2 -->|"Shared result to all 100"| G
    end
```

1. **Single-Flight Request Coalescing (Lock / Promise Sharing):** Only **1** request queries the DB for a missing key; all other concurrent callers wait on that in-flight promise and receive the same populated result.
2. **Jittered TTL:** Add a small random offset to expiration times (e.g., `TTL = 300s + rand(-30s, +30s)`) so thousands of keys seeded together don't all expire at the exact same second.

*(Bonus technique: **Probabilistic Early Expiration / Refresh-Ahead** — refresh very hot keys slightly before TTL hits `0`.)*

---

## 8. The 4-Line Decision Guide

1. **Read-heavy & simple?** → **Cache-Aside** *(with a **TTL** safety net)*.
2. **Want clean, shared read code across services?** → **Read-Through**.
3. **Reads must stay fresh right after writes?** → **Write-Through** *(or Cache-Aside + `DEL`)*.
4. **Heavy writes where slight lag is OK?** → **Write-Behind** *(protect with replication/durability — never risk unrecoverable payments)*.

---

## 9. Common Production Pitfalls Checklist
- [ ] Setting **no TTL** on cached keys → unbounded RAM growth and immortal stale values.
- [ ] Using **Write-Behind** for orders/payments without durable queues or replication.
- [ ] Caching every write with **Write-Through** when `90%` of written keys are never read (wasted RAM).
- [ ] Forgetting to **`DEL` / invalidate** from background workers, migrations, or secondary API services.
- [ ] Seeding thousands of keys with the **exact same TTL** (zero jitter) → synchronized expiry stampede.
- [ ] Letting a hot key expire during peak traffic with **no Single-Flight coalescing**.
- [ ] Confusing **eviction** (RAM full → LRU/LFU) with **expiration** (timer ended → TTL).

---

## 10. Interview Check (8 Questions)
1. **Why is Cache-Aside called "lazy loading"?** Items are only loaded into cache when actually requested — never eagerly on write.
2. **What is the biggest operational advantage of Cache-Aside over Read-Through?** On a cache outage, apps using Cache-Aside can fall back straight to the database instead of failing behind the cache layer.
3. **Why does Write-Through pay higher write latency?** Every write waits synchronously for both the cache update and the database commit (`~1 ms + ~40 ms = ~41 ms` illustrative).
4. **When is Write-Behind dangerous?** Whenever the cache loses power or crashes before flushing queued writes — acknowledged updates are permanently lost unless backed by replication or a durable log.
5. **Why combine `DEL` invalidation with a TTL instead of picking only one?** `DEL` delivers near-instant freshness on normal writes; TTL guarantees stale entries self-heal if a writer forgets or a race repopulates an old value.
6. **When does LFU beat LRU — and where does LFU struggle?** LFU protects consistently popular items from one-off scan bursts; it struggles when old viral keys accumulate massive hit counts and linger after traffic moves on (fixed with aging/decay).
7. **How does Single-Flight stop a Cache Stampede?** It coalesces duplicate concurrent misses for the same key so only one request hits the DB and every waiting caller shares the result.
8. **Why add jitter to TTL values?** Random offsets (`±10–20%`) spread key expirations over time so thousands of keys created together don't slam the database simultaneously.

---

*Created by **@DRAWNINTECH** — Visual System Design & Backend Engineering.*
