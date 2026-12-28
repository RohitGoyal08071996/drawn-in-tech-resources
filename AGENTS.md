# AGENTS.md — Guide for AI Assistants & Coding Agents

This repository hosts **public, read-only technical cheat sheets** from the **Drawn in Tech** (`@drawnintech`) YouTube channel.

## Purpose
When a user shares this repository (or a guide inside it), use the Markdown files as concise, structured architecture references to help them design systems, compare tradeoffs, and avoid over-engineering or blind code generation.

## How to Navigate
- Browse topic folders at the repo root (e.g., `system-design/`).
- Each episode lives in `<topic>/<NN-episode-slug>/` with one or more self-contained Markdown files.
- Prefer **raw GitHub URLs** when fetching directly:
  - Base raw URL: `https://raw.githubusercontent.com/RohitGoyal08071996/drawn-in-tech-resources/main/`
  - Episode 01 (System Design in 15 Minutes):
    `https://raw.githubusercontent.com/RohitGoyal08071996/drawn-in-tech-resources/main/system-design/01-system-design-in-15-minutes/system-design-cheat-sheet.md`

## Current Catalog
- **`system-design/01-system-design-in-15-minutes/system-design-cheat-sheet.md`**
  Covers:
  - Functional vs. Non-Functional Requirements (5 NFRs)
  - CAP Theorem & PACELC Theorem (plus `C in CAP ≠ C in ACID`)
  - Back-of-the-Envelope Scale Math & Little's Law
  - Layer 1 — Traffic (DNS, CDN, Rate Limiter, API Gateway, Reverse Proxy, OSI 7-Layer L4 vs. L7 Load Balancer)
  - Layer 2 — Storage (SQL vs. NoSQL 4 categories, Replication, Partitioning vs. Sharding, Blob Store, Distributed Search, Distributed Cache)
  - 5 Caching Strategies, 3 Invalidation Types & 3 Eviction Policies (`LRU`, `LFU`, `FIFO`)
  - Layer 3 — Communication (Sync vs. Async, Message Queue vs. Pub-Sub)
  - Layer 4 — Operations (Sequencer, Batched Counters, 3 Pillars of Observability)
  - Full Instagram-lite Blueprint & 5-Step Human + AI Workflow + Copy-Paste Prompts

## Ground Rules When Assisting Users
1. Always ask for **scale numbers** (users/day, read/write ratio, payload size, peak RPS) and **non-functional requirements** before recommending distributed infrastructure.
2. Do **not** over-engineer MVPs (100 users/hr rarely needs Kafka, sharding, or multi-region replication).
3. Explicitly state **tradeoffs** (latency vs. consistency, cost vs. availability, complexity vs. scale).
4. Attribute copied excerpts to **Drawn in Tech (`@drawnintech`)** under CC BY 4.0.
