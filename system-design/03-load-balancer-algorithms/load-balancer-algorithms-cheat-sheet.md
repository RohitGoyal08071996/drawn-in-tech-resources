# Load Balancer Algorithms & Production Tricks — Visual Cheat Sheet

> **Companion guide to the `@DRAWNINTECH` video:** *Load Balancer Algorithms & Production Tricks* (~7 min visual explainer)
>
> **Previous video:** [How Load Balancers Actually Work (4 min)](https://youtu.be/mVaI6Ch-CCE) · [Part 1 Cheat Sheet](https://github.com/RohitGoyal08071996/drawn-in-tech-resources/blob/main/system-design/02-load-balancers/load-balancer-cheat-sheet.md)

---

## 1. The Big Split: Static vs. Dynamic

Every load-balancing algorithm answers one question: **when the next request arrives, which healthy server gets it?**

```mermaid
flowchart LR
    REQ["Incoming Request"] --> LB["Load Balancer"]
    LB --> ST["Static Rules\n(Ignore live server load)"]
    LB --> DY["Dynamic Rules\n(Read live server state)"]
    ST --> RR["Round Robin"]
    ST --> WRR["Weighted Round Robin"]
    ST --> IP["IP Hash (hash % N)"]
    DY --> LC["Least Connections /\nWeighted Least Conn"]
    DY --> LRT["Least Response Time"]
    DY --> CH["Consistent Hashing\n(Hash Ring + vNodes)"]
```

- **Static rules** follow a preset formula or rotation — fast, zero tracking overhead, blind to what each server is doing right now.
- **Dynamic rules** watch live server signals (open connections, response latency) — smarter under uneven traffic, slightly more coordination overhead.
- **Consistent Hashing** sits in the cache-aware / sticky family: maps keys to a ring so adding or removing servers barely reshuffles state.

---

## 2. Static Algorithms (Simple, Predictable, Blind to Live Load)

### Round Robin
- **How it works:** Deals requests like cards in strict rotation: `App A → App B → App C → App A`.
- **When it shines:** Identical machines handling fast, uniform requests (e.g., quick product-page lookups).
- **What breaks (The Mixed-Request Trap):** Treats a **`20 ms`** product lookup and a **`10 s`** PDF invoice export as equal work.

| Time | Incoming Request | Round Robin Picks | State After Pick |
| :--- | :--- | :--- | :--- |
| `t = 0.0 s` | Heavy Invoice PDF (`10 s`) | `App A` | `A`: **1 heavy job** · `B`: idle · `C`: idle |
| `t = 0.2 s` | Product lookup (`20 ms`) | `App B` | `B` finishes at `0.22 s` → idle |
| `t = 0.4 s` | Product lookup (`20 ms`) | `App C` | `C` finishes at `0.42 s` → idle |
| `t = 1.0 s` | Product lookup (`20 ms`) | **`App A` (turn #4)** | **Queued behind `10 s` invoice while `B` & `C` sit idle!** |

### Weighted Round Robin
- **How it works:** Assigns a weight matching machine capacity. Example: `App A = 2` (twice as fast), `App B = 1`, `App C = 1` → out of every **4 requests**, `2` go to `A`, `1` to `B`, and `1` to `C`.
- **Naive vs. Smooth Weighted Round Robin (what Nginx actually uses):**
  - *Naive:* `A, A, B, C` — sends two back-to-back hits to `A` before rotating.
  - *Smooth:* `A, B, A, C` — preserves the exact `2:1:1` ratio while spreading requests evenly over time.
- **When it shines:** Mixed hardware fleets (e.g., `c6i.2xlarge` + `c6i.xlarge`) or **canary rollouts** (send `5–10%` of traffic to `v2`).
- **What breaks:** Still **blind to live load**. If all servers are identical and the *requests* are uneven, static weights don't help.

### IP Hash (`hash(client_ip) % N`)
- **How it works:** Hashes the caller's IP address and takes the remainder mod `N` (pool size) so the same IP lands on the same server — keeping local cache warm.
- **Two production traps:**
  1. **NAT hotspot:** An entire office Wi-Fi or mobile carrier shares **one public IP**, so thousands of real shoppers hammer the same server.
  2. **The Scaling Trap (`% N`):** Flash sale hits → you add **`Srv D`** (`N` goes from `3 → 4`). Almost every user's remainder changes **at once**, wiping out warm caches across the entire fleet.

| Shopper Key | Raw Hash | `% 3` (3 Servers) | `% 4` (Add `Srv D`) | Remapped? |
| :--- | :---: | :---: | :---: | :---: |
| User 1 | `10` | `1` (`App B`) | `2` (`App C`) | **YES** |
| User 2 | `11` | `2` (`App C`) | `3` (`App D`) | **YES** |
| User 3 | `12` | `0` (`App A`) | `0` (`App A`) | No |
| User 4 | `13` | `1` (`App B`) | `1` (`App B`) | No |
| User 5 | `14` | `2` (`App C`) | `2` (`App C`) | No |
| User 6 | `15` | `0` (`App A`) | `3` (`App D`) | **YES** |
| User 7 | `16` | `1` (`App B`) | `0` (`App A`) | **YES** |
| User 8 | `17` | `2` (`App C`) | `1` (`App B`) | **YES** |

> With simple `% N`, going from `N` to `N + 1` typically remaps **`~N / (N + 1)`** of all keys (above: **5 of 8** remap; across a full cycle of 12 values, **9 of 12 = 75%** remap when scaling `3 → 4`, and **`90%`** when scaling `9 → 10`!).

---

## 3. Dynamic Algorithms (Watch Real-Time Server Pressure)

### Least Connections *(+ Weighted Least Connections)*
- **Everyday analogy:** Grocery checkout lanes — you don't blindly pick lane 1 because it's next; you pick the **shortest line right now**.
- **How it works:** Tracks open in-flight requests per server and routes the next request to the lowest count.
  - Replay the stuck shopper: `App A` has `1` active connection (the `10 s` invoice); `App B` and `App C` are at `0` → shopper skips `A` and lands on `B` in milliseconds.
- **Weighted Least Connections formula:** Pick the server with the lowest **`active_connections / weight`**.

| Server | Weight | Open Connections | Score (`active / weight`) | Next Request? |
| :--- | :---: | :---: | :---: | :---: |
| `App A` (big) | `2` | `2` | **`1.0`** | Tied (lower score absorbs more!) |
| `App B` (small) | `1` | `1` | `1.0` | Tied |
| `App C` (small) | `1` | `2` | `2.0` | Skipped |

- **Best for:** Mixed request durations, file uploads, PDF exports, WebSockets, gRPC streams, and long-lived APIs.
- **Honesty check:** Fewer connections ≠ faster server. A struggling server with a slow database call or low CPU might still look "light" on open connections.

### Least Response Time
- **How it works:** Combines **active connections** with **recent reply latency** (e.g., EWMA — exponentially weighted moving average of TTFB / response time).
- **Fixes the "quietly slow" box:** If `App B` shows `0` open connections yet takes `500 ms` per reply due to GC pauses or noisy neighbors, Least Response Time steers shoppers toward a server that is **both free and fast**.
- **Watch out (Thundering Herd):** A brand-new cold server (no history yet) or freshly recovered box can suddenly look "fastest" and absorb a huge burst. Pair it with **slow-start warm-up** (gradually ramp traffic over `10–30 s`).

---

## 4. Consistent Hashing (Hash Ring)

Fixes the `hash(ip) % N` scaling trap for cache-warm routing and distributed storage.

```mermaid
flowchart LR
    U["Shopper / Cache Key"] --> H["Hash to 0°–360° Ring"]
    H --> CW["Walk Clockwise"]
    CW --> S["First Server (or vNode) Found"]
    NEW["Add Srv D between A & B"] -.-> MOVE["ONLY keys in arc (A → D] move!\nEveryone else stays warm."]
```

- **Exact scaling math (Average Keys Moved):**
  - **Plain modulo (`% N`):** `~N / (N + 1)` *(nearly everything remaps → cache storm)*.
  - **Consistent Hashing:** **`~K / N`** *(where `K` = total keys, `N` = new server count — adding a 4th server moves only `~25%` of keys instead of `~75%`!)*.
- **Virtual Nodes (vNodes):**
  - *Problem:* With only 3–4 physical servers, random placement leaves uneven arcs (one server gets half the clock face).
  - *Fix:* Place **`~100–200` virtual copies** per real server around the ring (`A1, A2, ...`, `B1, B2, ...`). Larger servers simply get **more virtual nodes** (built-in weighting!).
  - *Bonus:* When one server crashes, its load spreads evenly across *all* remaining servers instead of dumping `100%` onto one clockwise neighbor.
- **Guardrail (Celebrity / Hot Keys):** Consistent hashing still pins one viral item/key to one node. For extreme skew, use **Bounded-Load Consistent Hashing** (cap max load at `(1 + ε) × average`, spilling excess clockwise) or replicate hot keys.
- **Best for:** Distributed caches (Memcached, Redis Cluster), CDN edge routing, sharded databases, and stateful cache-warm microservices.

---

## 5. Three Production Tricks Every Backend Uses

### A. TLS Termination *(vs. Re-encryption vs. Passthrough)*
Imagine growing to **20 backend servers** (`App 1 … App 20`). Decrypting HTTPS on every box wastes CPU and scatters 20 SSL certificates — one missed renewal breaks a server.

| TLS Mode | Where HTTPS Decrypts | LB → Backend Traffic | Pros / Cons | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **TLS Termination** *(most common)* | At the Load Balancer edge | Plain `HTTP` *(inside private VPC)* | **1 cert**, lowest backend CPU, enables L7 routing/WAF | Standard web apps inside trusted private networks |
| **TLS Re-encryption (Bridging)** | Decrypt at LB, **re-encrypt** to backend | `HTTPS` *(or mTLS)* | Keeps L7 inspection **and** encrypts internal hops; slightly more CPU | Strict compliance (**PCI-DSS, HIPAA, zero-trust**) |
| **TLS Passthrough (L4)** | Never on LB — decrypts on backend | Raw encrypted `TCP` | Zero LB cert access, max privacy; **loses L7 HTTP routing** | High-security endpoints, custom client certs |

> **Rule of thumb:** Terminate at the edge for simplicity and speed; **re-encrypt** inside the network when compliance or zero-trust requires end-to-end encryption.

### B. Sticky Sessions vs. Externalized State (Redis)
Scenario: A shopper adds **three jackets** to their cart, stored only in `App A`'s local memory. `App A` crashes right before checkout — the shopper lands on `App B` and stares at an **empty cart**.

| Strategy | Where State Lives | Survives Server Crash? | Load Balance | Best Fit |
| :--- | :--- | :---: | :--- | :--- |
| **IP-Based Affinity** | Local server RAM | **No** | Poor (NAT hotspots) | Legacy apps without cookies |
| **Sticky Session Cookie** | Local server RAM (LB cookie pins user) | **No** *(cart lost!)* | Skewed by power users | Temporary bridge while migrating legacy stateful apps |
| **Shared Store (Redis)** | External in-memory cluster | **Yes** *(A, B & C share cart)* | **Even** (stateless apps) | **Default production choice** for carts & sessions |
| **Signed JWT *(auth only)*** | Client token header | Yes | Even | Auth identity (combine with Redis/DB for carts or instant token revocation) |

> **Tip:** Run Redis with **replication/persistence (AOF or failover sentinel/cluster)** so Redis itself doesn't become a single point of failure.

### C. Connection Draining (Graceful Shutdown)
Scenario: You deploy a fresh update to `App A` while a shopper is mid-payment (needs just **5 more seconds**). Pulling the plug immediately cuts their checkout short (`HTTP 502` / dropped socket).

```mermaid
flowchart LR
    H["HEALTHY\nAccepts new + active"] -->|"Deploy / SIGTERM"| D["DRAINING\nNO NEW requests"]
    D --> W["Wait for in-flight\n(e.g. 5s payment finishes)"]
    W -->|"Active == 0\nor Grace Period ends"| S["STOPPED / RESTARTED"]
```

- **The Hidden Trap (Two Timers Must Match!):**
  - **LB drain timeout** (e.g., AWS ALB `deregistration_delay` = `30–300 s`): how long the LB stops sending new traffic while keeping existing connections open.
  - **App shutdown grace period** (e.g., K8s `terminationGracePeriodSeconds`, Node/Go `server.shutdown()`): how long the process itself waits before force-killing active requests (`SIGKILL`).
  - If the app's grace period (`5 s`) is **shorter** than the payment (`10 s`), or shorter than LB propagation time, the payment **still gets cut short**.
- **Kubernetes Zero-Downtime Checklist:**
  1. Add a short **`preStop` sleep** (`5–15 s`) so the LB/kube-proxy removes the pod *before* the app closes its listening socket.
  2. Set `terminationGracePeriodSeconds` **longer than** `preStop sleep + longest normal request`.
  3. Move multi-minute tasks (video encodes, huge exports) to **async queues** — never block HTTP shutdown waiting on them.

---

## 6. Algorithm Comparison Matrix & Real-World Tool Names

| Algorithm | Category | Uses Live Load? | Mixed Sizes? | Reshuffles on Scale? | Common Names (Nginx / AWS / Envoy) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Round Robin** | Static | No | No | Low | Nginx default · AWS ALB `round_robin` |
| **Weighted Round Robin** | Static | No | Yes | Low | Nginx `weight=N` (smooth) · HAProxy `weight` |
| **IP Hash (`% N`)** | Static | No | Optional | **High (`~N/(N+1)`)** | Nginx `ip_hash` · HAProxy `source` |
| **Least Connections** | Dynamic | Yes (open conns) | w/ Weights | Low | Nginx `least_conn` · AWS `least_outstanding_requests` · Envoy `LEAST_REQUEST` |
| **Least Response Time** | Dynamic | Yes (latency + conns) | Yes | Low | Nginx Plus `least_time` · F5 `fastest` |
| **Consistent Hashing** | Ring | No (key hash) | w/ vNodes | **Minimal (`~K/N`)** | Nginx `hash $key consistent` · Envoy `RING_HASH` / `MAGLEV` |
| **Power of Two Choices** *(Bonus)* | Dynamic | Yes (2 random samples) | w/ Weights | Low | Envoy `LEAST_REQUEST` (choice=2) · HAProxy `random(2)` |

### Two Bonus Algorithms Worth Knowing by Name
- **Power of Two Choices (P2C):** Pick **2 servers at random**, send the request to whichever has fewer active connections. Gives near-optimal balancing at huge scale with minimal state tracking.
- **URL / Header / Tenant Hashing:** Same idea as IP Hash, but hashes a **path, user ID, API key, or tenant header** (`X-Tenant-Id`) — avoids office NAT hotspots completely.

---

## 7. Real-World Config Snippets (Mental Model)

**Nginx — Choosing the strategy + Consistent Hashing:**
```nginx
upstream store_backend {
    least_conn;                      # Or: hash $cookie_user_id consistent;
    server app1.internal weight=2;   # Stronger machine
    server app2.internal weight=1;
    server app3.internal weight=1;
}
```

**Kubernetes — Graceful Shutdown / Connection Draining:**
```yaml
spec:
  terminationGracePeriodSeconds: 45   # Must exceed preStop + max request time
  containers:
    - name: store-api
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 10"]  # Let LB stop routing first
```

---

## 8. The 4-Line Cheat Card

1. **Equal servers, fast jobs?** → **Round Robin** *(add weights if server sizes differ)*.
2. **Uneven jobs or slow nodes?** → **Least Connections** *(or **Least Response Time**)*.
3. **Cache stickiness that scales?** → **Consistent Hashing** *(with Virtual Nodes)*.
4. **Logged-in users and carts?** → **Redis**, not sticky cookies *(plus **TLS Termination** & **Connection Draining** in production)*.

---

## 9. Common Production Pitfalls Checklist
- [ ] Using **Round Robin** on endpoints mixing fast lookups (`20 ms`) with heavy exports (`10 s`).
- [ ] Using **IP Hash** without thinking about office/carrier NAT hotspots or `% N` cache storms on autoscale.
- [ ] Skipping **slow-start warm-up** after a node restarts under Least Response Time / Least Connections.
- [ ] Running **Consistent Hashing** without enough virtual nodes (`100–200`/node) — causes skewed arcs.
- [ ] Terminating TLS with plain internal HTTP when compliance requires **re-encryption (mTLS / end-to-end TLS)**.
- [ ] Storing shopping carts/sessions in **local server memory** behind sticky cookies instead of **Redis**.
- [ ] Setting `terminationGracePeriodSeconds` shorter than the LB drain timer or missing a `preStop` delay → `HTTP 502` bursts on every deploy.

---

## 10. Interview Check (8 Questions)
1. **Why does Round Robin break on mixed workloads?** Equal request count ≠ equal CPU or time — slow exports pile up on one server while fast lookups finish instantly on others.
2. **What is the difference between naive and smooth Weighted Round Robin?** With `A=2, B=1, C=1`, naive sends `A, A, B, C` (bursts on `A`), while smooth sends `A, B, A, C` (same ratio, smoother spacing).
3. **What are the two traps of `hash(client_ip) % N`?** NAT hotspots (many users behind one IP) and massive cache remapping (`~N/(N+1)` keys move whenever `N` changes).
4. **How do Virtual Nodes fix Consistent Hashing?** They scatter multiple copies per physical server (`~100–200`) around the ring — balancing arcs, supporting weights, and spreading a dead node's load evenly instead of crushing one neighbor.
5. **What is the difference between TLS Termination, Re-encryption, and Passthrough?** Termination decrypts once at the LB (fast, 1 cert, plain internal HTTP); Re-encryption decrypts then re-encrypts to backends (compliance + L7 routing); Passthrough leaves TLS untouched end-to-end at L4 (no L7 routing).
6. **Why is Redis better than sticky sessions for shopping carts?** Sticky sessions skew load and lose carts if a server crashes; Redis keeps app servers stateless so any surviving server reads the exact same cart.
7. **Why do deployments still return `502` errors even with Connection Draining enabled?** Often because the app's own shutdown grace period is too short or it closes its socket immediately on `SIGTERM` before the LB finishes propagating the removal (fix with a `preStop` sleep + matched timers).
8. **How does Power of Two Choices (P2C) scale dynamic routing?** Sampling just 2 random servers and picking the less loaded one avoids scanning thousands of backends while keeping queue skew dramatically lower than pure random routing.

---

*Created by **@DRAWNINTECH** — Visual System Design & Backend Engineering.*
