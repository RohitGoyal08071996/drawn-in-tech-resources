# Load Balancers — Visual Cheat Sheet & System Design Guide

> **Companion guide to the `@DRAWNINTECH` video:** *How Load Balancers Actually Work* (~4 min visual explainer)
>
> Designed for developers preparing for system design interviews or brushing up on backend fundamentals.

---

## 1. The Core Problem: Why One Server Fails

When traffic spikes, a single application server hits **CPU, memory, network, or disk limits** and becomes a **Single Point of Failure (SPOF)** — returning slow responses or `HTTP 503 Service Unavailable`.

| Approach | How It Works | Pros | Limits |
|---|---|---|---|
| **Vertical Scaling (Scale Up)** | Upgrade CPU, RAM, or disk on *one* machine | Simple, zero app changes | Hardware ceiling, steep cost, still a **SPOF** |
| **Horizontal Scaling (Scale Out)** | Add multiple smaller servers side by side | Elastic capacity, fault tolerance | Users need a single entry point to route traffic |

---

## 2. How Requests Actually Flow

Instead of exposing backend server IP addresses directly, **DNS** points clients to **one public front door** — the **Load Balancer**.

```mermaid
flowchart LR
    C["Client (Browser / App)"] --> D["DNS (myapp.com)"]
    D --> LB["Load Balancer (203.0.113.10)"]
    LB --> A1["App 1 (10.0.1.1)"]
    LB --> A2["App 2 (10.0.1.2)"]
    LB --> A3["App 3 (10.0.1.3)"]
```

- **Outside view:** One fast, reliable endpoint (`myapp.com`).
- **Inside view:** Traffic spread across a healthy pool of private backend servers.

### Reverse Proxy vs. Load Balancer
- A **Reverse Proxy** sits in front of backend servers to handle **security, caching, compression, or TLS termination**.
- A **Load Balancer** is a specialized reverse proxy whose primary job is **distributing incoming traffic** across multiple healthy servers.

---

## 3. Health Checks (Fault Tolerance)

If a server crashes at 3 AM, the load balancer detects it and stops routing traffic to it automatically.

| Type | Mechanism | Best For |
|---|---|---|
| **Active Health Check** | LB periodically pings each server (e.g., `GET /health` every `5s`). Repeated failures mark the node `UNHEALTHY`. | Catching silent hangs, crashed processes, bad deploys |
| **Passive Health Check** | LB monitors real user traffic for repeated `5xx` errors, timeouts, or connection resets and backs off automatically. | Detecting partial failures or downstream saturation |

**Lifecycle:** `200 OK (Healthy)` → `Timeout / 5xx (Failed)` → `Backed off & Removed` → `Passes checks again` → `Traffic resumes`.

---

## 4. Layer 4 vs. Layer 7 Load Balancing (OSI Model)

```mermaid
flowchart TB
    L7["L7 · Application (HTTP / HTTPS) — Smart Routing"]
    L6["L6 · Presentation"]
    L5["L5 · Session"]
    L4["L4 · Transport (TCP / UDP) — Raw Speed"]
    L3["L3 · Network (IP)"]
    L2["L2 · Data Link"]
    L1["L1 · Physical"]
    L7 --- L6 --- L5 --- L4 --- L3 --- L2 --- L1
```

| Dimension | Layer 4 (Transport) | Layer 7 (Application) |
|---|---|---|
| **Protocols** | `TCP`, `UDP` | `HTTP`, `HTTPS`, `gRPC`, `WebSockets` |
| **What It Reads** | Only `IP + Port` (never opens payload) | URL path, headers, cookies, HTTP method |
| **Routing Examples** | Forward raw packets straight to a server pool | `/api/*` → API Pool, `/images/*` → Media Pool |
| **Speed / Overhead** | **Blazingly fast**, lowest CPU overhead | Slightly higher latency (parses HTTP & terminates TLS) |
| **Best For** | Raw throughput, gaming, databases, TCP services | Microservices, APIs, A/B testing, auth, rate limiting |
| **Cloud Examples** | AWS NLB, GCP TCP/UDP Proxy LB | AWS ALB, GCP HTTP(S) LB, NGINX, Envoy, HAProxy |

> **Rule of thumb:** Use **Layer 4** for **raw speed**, and **Layer 7** for **smart routing**.

---

## 5. High Availability (Preventing LB SPOF)

Putting all traffic through a single load balancer simply moves the single point of failure one step forward. Production systems run load balancers in **redundant pairs**:

### Active–Passive
- **LB-1 (Active)** handles `100%` of traffic.
- **LB-2 (Standby)** monitors a **heartbeat** from LB-1.
- If LB-1 fails, LB-2 automatically takes over the virtual IP (`VRRP` / floating IP).

### Active–Active
- **Multiple LBs** serve traffic **simultaneously** (e.g., `50% / 50%`).
- Traffic is distributed across them via **DNS round-robin** or **BGP Anycast**.
- Zero idle hardware and much higher total capacity.

---

## 6. Quick-Reference Preview (Algorithms & Production Topics)

> *Covered in depth in the follow-up video.*

### Load Balancing Algorithms
| Algorithm | Type | How It Picks a Server | When to Use |
|---|---|---|---|
| **Round Robin** | Static | Cycles sequentially (`1 → 2 → 3 → 1`) | Identical servers, uniform requests |
| **Weighted Round Robin** | Static | Assigns higher share to stronger machines | Mixed server capacities |
| **IP Hash** | Static | `hash(client_ip) % N` maps user to one server | Simple affinity (breaks when `N` changes) |
| **Least Connections** | Dynamic | Picks server with fewest active connections | Long-lived connections (WebSockets, APIs) |
| **Least Response Time** | Dynamic | Picks server with lowest latency + fewest conns | Variable backend latency |
| **Consistent Hashing** | Dynamic | Hash ring minimizes reshuffling when nodes change | Distributed caches, stateful routing |

### Production Concepts
- **SSL/TLS Termination:** Decrypt HTTPS at the LB so backend servers avoid CPU overhead (use end-to-end TLS / re-encryption for strict compliance).
- **Sticky Sessions (Session Affinity):** Route a user back to the same server via cookies or IP hash — *prefer externalizing state to Redis when possible*.
- **Connection Draining (Graceful Shutdown):** Stop sending *new* requests to a server being deployed while letting in-flight requests finish.
- **Rate Limiting & WAF:** Block abusive bursts at the L7 edge before they touch application servers.

---

## 7. Quick Interview Check (5 Questions)
1. **Why can't DNS alone replace a load balancer?** DNS records are cached by clients/ISPs (TTL), so failover is slow and DNS cannot run real-time health checks or L7 routing.
2. **When would you choose L4 over L7?** High-throughput non-HTTP workloads (databases, VoIP, gaming) or when you need ultra-low latency with static IP/port forwarding.
3. **What's the risk of sticky sessions?** If one server receives heavy traffic from power users or crashes, sessions are lost and load becomes unbalanced.
4. **How do active and passive health checks complement each other?** Active catches dead servers even during low traffic; passive catches real-world errors/timeouts immediately under load.
5. **What happens if a load balancer dies?** Nothing if you use **Active–Passive** (floating IP failover) or **Active–Active** (DNS/Anycast across multiple healthy LBs).

---

*Created by **@DRAWNINTECH** — Visual System Design & Backend Engineering.*
