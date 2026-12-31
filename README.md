<p align="left">
  <img src="./assets/hero.svg" alt="George Joseph — Backend systems, concurrency, and competitive programming" width="100%" />
</p>

<p align="left">
  <a href="https://github.com/georgejosephcodes">GitHub</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/georgejosephx">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/georgejosephcodes/CP-Templates">CP Templates</a> &nbsp;·&nbsp;
  <a href="https://github.com/georgejosephcodes/Backend.Knowledge">Backend Notes</a>
</p>

## Featured Systems

### RushLock &nbsp;<sub>[`Source`](https://github.com/georgejosephcodes/RushLock) · [`Live App`](https://rushlock.vercel.app/)</sub>

Flash-sale reservation engine built to eliminate PostgreSQL row-lock contention under burst traffic.

<p align="left">
  <img src="./assets/rushlock.svg" alt="RushLock architecture schematic showing atomic Redis Lua reservation, 409 zero-DB reject path, and async write-behind Streams to Postgres 16" width="100%" />
</p>

Stock decrements, 1-per-user caps, hold creation, and Redis `TIME` checks execute atomically inside `reserve_stock.lua`. Accepted holds flush asynchronously through Redis Streams (`XREADGROUP` + `XAUTOCLAIM` crash recovery) into Postgres 16 with idempotent `ON CONFLICT` upserts, while `holds:expiry` reclaims abandoned reservations every 2s.

---

### CacheIQ &nbsp;<sub>[`Source`](https://github.com/georgejosephcodes/CacheIQ) · [`Live App`](https://cache-iq.vercel.app)</sub>

Two-layer semantic caching proxy for RAG pipelines, ordering lookups strictly by cost.

<p align="left">
  <img src="./assets/cacheiq.svg" alt="CacheIQ latency waterfall showing 2ms Redis exact hit, 16ms pgvector semantic hit, and 841ms LLM fallback on a log scale" width="100%" />
</p>

Incoming queries check Redis SHA-256 (`+ kb_version`) before computing local `all-MiniLM-L6-v2` (384-dim) embeddings for `pgvector` HNSW cosine similarity (`>= 0.85`). Concurrent misses are deduplicated via `SET NX EX` single-flight locks, while document CRUD and batch imports run through BullMQ workers (`/admin/queues`) with OpenAPI docs at `/docs`.

---

### Loopless &nbsp;<sub>[`Source`](https://github.com/georgejosephcodes/Loopless) · [`Live App`](https://loopless-nine.vercel.app/)</sub>

Agentic trip planner pairing a 6-node LangGraph SSE pipeline with a compiled C++ Held-Karp TSP optimizer.

<p align="left">
  <img src="./assets/loopless.svg" alt="Loopless architecture showing 6-node LangGraph SSE pipeline feeding a native C++ Held-Karp exact TSP solver" width="100%" />
</p>

Geoapify geocoding and Haversine radius validation guard against coordinate hallucination before OpenRouteService road matrices (cached 30 days in Redis) feed a compiled C++ (`g++ -O3`) bitmask DP solver supporting exact round-trip and fixed-endpoint one-way routes (`n <= 16`). Multi-user edits sync live over Clerk-authenticated `Socket.IO` rooms.

## Other Projects

| Project | What it does | Stack | Key metric |
| --- | --- | --- | --- |
| [**jobmq**](https://github.com/georgejosephcodes/jobmq) | Multi-instance job scheduler using only Postgres (`SKIP LOCKED`, lease tokens, heartbeats) | `Go` · `PostgreSQL` | Recovered `1,000` queued jobs post-crash |
| [**RepoPilot**](https://github.com/georgejosephcodes/RepoPilot) | Codebase assistant with AST-aware indexing, RAG vector search, and source citations | `Go` · `RAG` | Source-level grounded answers |
| [**Agli-Train**](https://github.com/georgejosephcodes/Agli-Train) · [Live](https://main.d3daqqm9dypcom.amplifyapp.com/) | Real-time transit utility: "Know before your next train goes." | `TypeScript` | Live deployment |
| [**MedInventory**](https://github.com/georgejosephcodes/MedInventory) · [Live](https://medinventory2.netlify.app/login) | Hospital inventory with FEFO issuance, Redis locks, audit logs, and anomaly detection | `Node.js` · `Redis` · `Flask` | End-to-end transactional audit trail |

## Competitive Programming & Honors

| Platform / Event | Standing | Details |
| --- | --- | --- |
| **Adobe University Hackathon 2026** | Top 400 teams | Out of 300,000+ participants |
| **Google Big Code 2026** | Round 2 qualifier | Top 1,500 / 15,000+ |
| **Flipkart GRiD 8.0** | National semi-finalist | National engineering track |
| **LeetCode** | Knight | 1905 peak rating |
| **CodeChef** | 4-Star | 1811 peak · Global #196 |
| **Codeforces** | Specialist | 1520 peak · Global #664 (Div 4) |

> 2,000+ problems solved across 130+ contests · [Templates](https://github.com/georgejosephcodes/CP-Templates) · [Solutions](https://github.com/georgejosephcodes/CP-Solutions) · [LeetCode](https://github.com/georgejosephcodes/Leetcode)

## Stack

| Layer | Technologies |
| --- | --- |
| **Languages** | ![Go](https://img.shields.io/badge/Go-131820?style=flat-square&logo=go&logoColor=00ADD8) ![TypeScript](https://img.shields.io/badge/TypeScript-131820?style=flat-square&logo=typescript&logoColor=3178C6) ![C++](https://img.shields.io/badge/C++-131820?style=flat-square&logo=cplusplus&logoColor=00599C) ![Java](https://img.shields.io/badge/Java-131820?style=flat-square&logo=openjdk&logoColor=F0F3F6) ![C](https://img.shields.io/badge/C-131820?style=flat-square&logo=c&logoColor=A8B9CC) ![Python](https://img.shields.io/badge/Python-131820?style=flat-square&logo=python&logoColor=3776AB) ![JavaScript](https://img.shields.io/badge/JavaScript-131820?style=flat-square&logo=javascript&logoColor=F7DF1E) ![SQL](https://img.shields.io/badge/SQL-131820?style=flat-square&logo=mysql&logoColor=4479A1) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-131820?style=flat-square&logo=nodedotjs&logoColor=5FA04E) ![Express](https://img.shields.io/badge/Express-131820?style=flat-square&logo=express&logoColor=F0F3F6) ![Socket.IO](https://img.shields.io/badge/Socket.IO-131820?style=flat-square&logo=socketdotio&logoColor=F0F3F6) ![Flask](https://img.shields.io/badge/Flask-131820?style=flat-square&logo=flask&logoColor=F0F3F6) ![Nginx](https://img.shields.io/badge/Nginx-131820?style=flat-square&logo=nginx&logoColor=009639) ![BullMQ](https://img.shields.io/badge/BullMQ-131820?style=flat-square&logo=redis&logoColor=DC382D) |
| **Data & Cache** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_pgvector-131820?style=flat-square&logo=postgresql&logoColor=60A5FA) ![Redis](https://img.shields.io/badge/Redis_(Lua_·_Streams)-131820?style=flat-square&logo=redis&logoColor=DC382D) ![MongoDB](https://img.shields.io/badge/MongoDB-131820?style=flat-square&logo=mongodb&logoColor=47A248) |
| **AI & Infra** | ![Gemini](https://img.shields.io/badge/Gemini_API-131820?style=flat-square&logo=googlegemini&logoColor=60A5FA) ![LangGraph](https://img.shields.io/badge/LangGraph-131820?style=flat-square&logo=langchain&logoColor=F0F3F6) ![MiniLM-L6-v2](https://img.shields.io/badge/MiniLM--L6--v2-131820?style=flat-square&logo=huggingface&logoColor=FFD21E) ![scikit-learn](https://img.shields.io/badge/scikit--learn-131820?style=flat-square&logo=scikitlearn&logoColor=F7931E) ![Docker](https://img.shields.io/badge/Docker-131820?style=flat-square&logo=docker&logoColor=2496ED) ![Linux](https://img.shields.io/badge/Linux-131820?style=flat-square&logo=linux&logoColor=FCC624) ![Git](https://img.shields.io/badge/Git-131820?style=flat-square&logo=git&logoColor=F05032) |

## Open Source

Merged bug fixes in external repositories:

| Repo | PR | Summary | Shipped |
| --- | --- | --- | --- |
| [`mark3labs/mcp-go`](https://github.com/mark3labs/mcp-go) | [`#1713`](https://github.com/mark3labs/mcp-go/pull/1713) | Prevent `time.Duration` overflow in task TTL cleanup | Merged (`6b7c970`) |
| [`punkpeye/fastmcp`](https://github.com/punkpeye/fastmcp) | [`#800`](https://github.com/punkpeye/fastmcp/pull/800) | Treat infinite or overflowing `DiskStore` TTL as non-expiring | `v4.33.0` |
| [`punkpeye/fastmcp`](https://github.com/punkpeye/fastmcp) | [`#796`](https://github.com/punkpeye/fastmcp/pull/796) | Harden `ConsentManager` default key and cookie validation | `v4.32.0` |

## Activity

<p align="left">
  <a href="https://github.com/Sur1ive/contribution-fx">
    <img src="https://raw.githubusercontent.com/georgejosephcodes/georgejosephcodes/output/fx2-dark.svg" alt="Contribution FX animated commit graph" width="100%" />
  </a>
</p>
