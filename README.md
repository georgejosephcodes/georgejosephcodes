<p align="left">
  <img src="./assets/hero-console.svg" alt="George Joseph — Backend Systems & Distributed Concurrency Console" width="100%" />
</p>

[![GitHub](https://img.shields.io/badge/GitHub-georgejosephcodes-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/georgejosephcodes)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-georgejosephx-0969DA?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/georgejosephx)

---

## Featured Systems

### `01` RushLock — Flash-Sale & Ticket Booking Engine

[![Source](https://img.shields.io/badge/Source-RushLock-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/georgejosephcodes/RushLock)
[![Live API](https://img.shields.io/badge/Live_API-Scalar_Docs-0969DA?style=flat-square)](https://flashdrop-fogw.onrender.com/docs)

<p align="left">
  <img src="./assets/rushlock-pipeline.svg" alt="RushLock animated Redis Lua and Streams ingest pipeline" width="100%" />
</p>

- **Atomic Redis ingest:** Executes stock decrements, 1-per-user caps, synchronous hold creation, and Redis `TIME` checks inside `reserve_stock.lua`, eliminating PostgreSQL row-lock contention under burst load.
- **Crash-safe write-behind:** Sequences transitions via Redis Streams (`XREADGROUP` + `XAUTOCLAIM` recovery), flushing batches (`50` rows or `500 ms`) with idempotent `ON CONFLICT` upserts and sorted-set hold reclamation (`holds:expiry`).
- **Measured:** `5,000 req/s` single-process (`31 ms` p50, `73 ms` p99) · `3,334 req/s` avg in Compose across `10,000` requests (`200` conns) · `100/100` orders · `0` oversold · `3` Postgres connections · `12/12` integration tests.

---

### `02` CacheIQ — Two-Layer Semantic Cache for RAG

[![Source](https://img.shields.io/badge/Source-CacheIQ-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/georgejosephcodes/CacheIQ)

<p align="left">
  <img src="./assets/cacheiq-pipeline.svg" alt="CacheIQ animated two-layer semantic RAG cache pipeline" width="100%" />
</p>

- **Cost-first cache ordering:** Checks Redis SHA-256 (`+ kb_version`) exact match (`POST /api/chat`) before computing local `Xenova/all-MiniLM-L6-v2` (384-dim) embeddings and querying `pgvector` HNSW cosine similarity (`>= 0.85`).
- **Async ingestion & control plane:** Exposes `POST /api/documents`, `DELETE /api/documents/:id`, `POST /admin/batch-import`, and `PUT /admin/invalidate` backed by BullMQ workers (Bull Board at `/admin/queues`), `SET NX EX` single-flight locking, `/api/metrics`, and Scalar OpenAPI docs (`/docs`).
- **Measured:** `98.5%` cache hit rate (`985/1,000` queries, `0` errors), cutting `841 ms` p50 LLM misses down to `2 ms` (Redis exact hit) and `16 ms` (`pgvector` semantic hit).

---

### `03` Loopless — Agentic Trip Planner & C++ Route Optimizer

[![Source](https://img.shields.io/badge/Source-Loopless-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/georgejosephcodes/Loopless)
[![Live App](https://img.shields.io/badge/Live_App-loopless-0969DA?style=flat-square)](https://loopless-nine.vercel.app/)

<p align="left">
  <img src="./assets/loopless-tsp.svg" alt="Loopless animated LangGraph pipeline and C++ Held-Karp TSP tour" width="100%" />
</p>

- **6-node LangGraph pipeline:** Streams SSE updates (`POST /api/ai-plan`) with Geoapify geocoding and Haversine radius validation to prevent coordinate hallucination.
- **Native C++ Held-Karp solver:** Compiled binary (`g++ -O3`, `O(n² · 2ⁿ)`, `n <= 16`) computing exact round-trip and fixed-endpoint one-way routes over OpenRouteService matrices, paired with multi-tier Redis caching and Clerk-authenticated `Socket.IO` rooms.
- **Measured:** C++ TSP solves in `6.77 ms` (`n = 4`), `7.96 ms` (`n = 12`), and `27.95 ms` (`n = 16`) · `56/56` backend tests passing.

---

### `04` JobMQ — Concurrent Job Scheduler in Go

[![Source](https://img.shields.io/badge/Source-jobmq-18181B?style=flat-square&logo=github&logoColor=white)](https://github.com/georgejosephcodes/jobmq)

<p align="left">
  <img src="./assets/jobmq-workers.svg" alt="JobMQ animated Go worker pool and PostgreSQL lease heartbeat flow" width="100%" />
</p>

- **Postgres-only coordination:** Schedules and executes concurrent jobs across multiple Go instances without Redis, Kafka, or external lock services.
- **Failure-window isolation:** Combines capacity-aware bounded fetching, `FOR UPDATE SKIP LOCKED` claiming, lease-token-validated completions, instance heartbeats, and durable retry budgets (`failure_count` / `max_failures`).
- **Measured:** Verified recovery of `1,000` queued jobs after a forced instance crash.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-18181B?style=flat-square&logo=go&logoColor=00ADD8) ![C++](https://img.shields.io/badge/C++-18181B?style=flat-square&logo=cplusplus&logoColor=00599C) ![Java](https://img.shields.io/badge/Java-18181B?style=flat-square&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-18181B?style=flat-square&logo=c&logoColor=A8B9CC) ![Python](https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=3776AB) ![JavaScript](https://img.shields.io/badge/JavaScript-18181B?style=flat-square&logo=javascript&logoColor=F7DF1E) ![SQL](https://img.shields.io/badge/SQL-18181B?style=flat-square&logo=mysql&logoColor=4479A1) |
| **Backend & Real-Time** | ![Node.js](https://img.shields.io/badge/Node.js-18181B?style=flat-square&logo=nodedotjs&logoColor=339933) ![Express](https://img.shields.io/badge/Express-18181B?style=flat-square&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-18181B?style=flat-square&logo=socketdotio&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-18181B?style=flat-square&logo=flask&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-18181B?style=flat-square&logo=nginx&logoColor=009639) |
| **Data & Caching** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_/_pgvector-18181B?style=flat-square&logo=postgresql&logoColor=4169E1) ![Redis](https://img.shields.io/badge/Redis_(Lua_·_Streams)-18181B?style=flat-square&logo=redis&logoColor=DC382D) ![MongoDB](https://img.shields.io/badge/MongoDB-18181B?style=flat-square&logo=mongodb&logoColor=47A248) |
| **AI & ML** | ![Gemini](https://img.shields.io/badge/Gemini_API-18181B?style=flat-square&logo=googlegemini&logoColor=4285F4) ![LangGraph](https://img.shields.io/badge/LangGraph-18181B?style=flat-square&logo=langchain&logoColor=white) ![all-MiniLM-L6-v2](https://img.shields.io/badge/all--MiniLM--L6--v2-18181B?style=flat-square&logo=huggingface&logoColor=FFD21E) ![scikit-learn](https://img.shields.io/badge/scikit--learn-18181B?style=flat-square&logo=scikitlearn&logoColor=F7931E) ![BullMQ](https://img.shields.io/badge/BullMQ-18181B?style=flat-square&logo=redis&logoColor=DC382D) |
| **Frontend & Infra** | ![React](https://img.shields.io/badge/React-18181B?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-18181B?style=flat-square&logo=tailwindcss&logoColor=06B6D4) ![Docker](https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=2496ED) ![Linux](https://img.shields.io/badge/Linux-18181B?style=flat-square&logo=linux&logoColor=FCC624) ![Git](https://img.shields.io/badge/Git-18181B?style=flat-square&logo=git&logoColor=F05032) ![Postman](https://img.shields.io/badge/Postman-18181B?style=flat-square&logo=postman&logoColor=FF6C37) |

---

## Competitive Programming & Honors

<p align="left">
  <img src="./assets/cp-telemetry.svg" alt="Competitive programming ratings and engineering honors telemetry" width="100%" />
</p>

---

## Earlier & Supporting Projects

| Project | Focus | Stack | Links |
|---|---|---|---|
| **RepoPilot** | Repository assistant using AST-aware indexing, RAG, vector search, and source-level citations | `Go` · `RAG` | [Source](https://github.com/georgejosephcodes/RepoPilot) |
| **MedInventory** | Hospital inventory system with FEFO stock issuance, Redis distributed locks, audit logs, and anomaly detection | `Node.js` · `MongoDB` · `Redis` · `Flask` · `scikit-learn` | [Source](https://github.com/georgejosephcodes/MedInventory) · [Live](https://medinventory2.netlify.app/login) |
| **SevaLink** | Volunteer coordination platform with geospatial filtering, Firebase live sync, and Gemini assistance | `React` · `Node.js` · `Firebase` · `Google Maps API` | — |

---

## Commit Activity

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/georgejosephcodes/georgejosephcodes/output/snake-terminal.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/georgejosephcodes/georgejosephcodes/output/snake-light.svg" />
    <img src="https://raw.githubusercontent.com/georgejosephcodes/georgejosephcodes/output/snake-terminal.svg" alt="GitHub Contribution Snake" width="100%" />
  </picture>
</p>
