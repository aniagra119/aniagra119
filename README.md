### Hi, I'm Anirudh Agrawal 👋

**Software Development Engineer — Backend & Distributed Systems** in Bengaluru | **IIT Roorkee '20** | **ex-Meragi**, **ex-Yulu (SDE II)**

`Python (3.11/3.12)` · `Java 21` · `TypeScript` · `FastAPI` · `Django 4.2/DRF` · `Node.js` · `Spring Boot 3.x` · `WebSockets` · `LangGraph` · `PostgreSQL (pgvector HNSW)` · `MySQL` · `SQLite` · `Redis` · `Celery` · `Docker` · `AWS (S3, EC2, Athena)` · `Caddy` · `GitHub Actions` · `pytest` · `JUnit 5`

#### Featured Live Flagship — 🎲 [MeepleTable](https://github.com/aniagra119/meepletable)
**[Live App](https://rollnight.duckdns.org)** · **[Source](https://github.com/aniagra119/meepletable)** · **[Low-Level Design](https://github.com/aniagra119/meepletable/blob/main/docs/LLD.md)** · **[AWS & DuckDNS CI/CD](https://github.com/aniagra119/meepletable/blob/main/docs/DEPLOYMENT.md)**

Zero-friction, mobile-first online board game arena (**8 complete playable games**: *Century: Spice Road, Wingspan, Decrypto, Faraway, Classic Art, Skull King, Jungo, Dixit*) built as a strict unidirectional TypeScript monorepo (`pnpm`, Node 22+, React 19 PWA, Fastify 5, `ws`, `node:sqlite`).
- **Deterministic Plugin Engine:** Pure `GameDefinition` contract, Mulberry32 `SeededRNG`, unified sequential/simultaneous turn model (`getActivePlayers`), decoupled `phaseBanner.ts` chrome adapter, zero-cheat **Tactical / Chill bot AI** across all 8 games (incl. 330-word thematic Decrypto clue bank), and undo locked automatically once hidden information is revealed.
- **Real-Time Hardening, Recovery & Social Play:** First-frame WS `auth` (no query-string tokens), strict CORS/CSP, graceful `SIGTERM` (`server_restarting` + WAL checkpoint), `GET /api/metrics`, per-room lock serialization (`withLock` + idle key eviction), atomic `BEGIN IMMEDIATE` room+log writes with DB-level version CAS & idempotent boot migrations, single-read `createBroadcastProjector` with per-socket `maskState`, dead-socket reaping, single-hop proxy IP trust, jittered mobile reconnect + `409` auto-resync, vote-out to bot (majority quorum + 2-player online guard) / step-out / stand-in / reclaim / offline host claim, **manual room close** (`DELETE /api/rooms/:code` + WS `room_closed`) + **5-min auto-cleanup janitor**, switch-game keep-crew + Tonight's Crown standings, reactions, turn nudge, and shareable scoreboard.
- **Verified CI/CD:** **106 Vitest tests** (4 engine + 79 game rules/contracts/bot AI + 23 server/WS E2E), **Playwright `375×812` mobile Chromium smoke gate**, Biome linting, and zero-touch GitHub Actions deployment to **AWS EC2 + DuckDNS (`rollnight.duckdns.org`) + Caddy 2 auto-TLS** with hot pre-deploy SQLite `.backup` snapshots and automatic `:previous` image rollback on failed `/api/health` checks.

```mermaid
flowchart LR
    WEB["React 19 PWA<br/>(Lazy Game Chunks)"] <-->|"HTTPS / WSS"| CADDY["Caddy 2 Auto-TLS<br/>(rollnight.duckdns.org)"]
    CADDY <--> SRV["Fastify 5 + WsHub<br/>(maskState + Room Locks)"]
    SRV --> ENG["Pure Plugin Engine<br/>(8 Games, SeededRNG)"]
    SRV --> DB["SQLite WAL (EBS)<br/>+ Atomic CAS & Janitor"]
    GH["GitHub Actions CI/CD<br/>(106 Vitest + Playwright 375px)"] -->|"Hot .backup +<br/>Auto-Rollback"| SRV
```

#### What I've Built in Production
- **Meragi Celebrations (Backend & Production AI Systems):**
  - **SQL Analyst V2:** `FastAPI` + `LangGraph` (*Planner → Executor → Validator → Synthesizer* over 9 semantic YAML schemas), non-root **DinD** sandbox, **SSE streaming** (`graph.astream`), and `Redis` sessions.
  - **AI BOM Platform:** Supervisor-routed 4-worker copilot, paginated attribute-filtered **`pgvector` HNSW** search (768-dim Gemini embeddings) + daily material usage graph, **3-day sliding-TTL Redis HITL**, **3-day Redis TTL soft-reservation holds** (`available = DB - Redis_held`), and daily consolidation of mandatory-reason human edits.
  - **Customer Context & Call Pipeline:** AWS VPC telephony → `S3` → `PENDING → IN_PROGRESS → DONE` idempotent state machine; **lazy on-demand parallel fan-out** + nightly batch drain serialized via **RabbitMQ/Celery** and **Redis `SET NX EX`** locks.
  - **WhatsApp AI Agent & Core:** `wwebjs` → `wuzapi` gateway with async burst debouncer (LRU idempotency, jittered `asyncio.Task` coalescing, `in_flight` guards), `django-rest-knox` **2FA/OTP & PII masking**, PO locking across 5 financial/tax models, and **Uber H3** indexing.
- **Yulu Bikes (SDE II — Multi-Tenant Platform, Rule Engines & Data Pipelines):**
  - **Fleet-Scoped RBAC:** Centralized **Node.js + Redis** RBAC service across ops, inventory, and Yuzen; multi-tenant JWT fleet claims + TTL Redis write-around invalidation launched in **Indore** (template for **20–30 cities**).
  - **Composable Coupon & Rule Engine:** Re-architected legacy flat coupons into normalized *services, benefits, constraints* for zero-deploy cohort targeting & caps, helping cut promo burn from **15% → 8%**.
  - **Yulu DeX B2B & Analytics:** Split corporate backend (~60% revenue), fixed `corp_id` IDOR (`sessionStorage` tab isolation), built prorated/prepaid billing cron, and **Amazon Athena → MySQL** rollup crons eliminating live 100K+-row scans.

#### Production Architecture Snapshots

**1. Meragi — AI BOM Platform, Lazy-on-Demand Context Pipeline & SQL Analyst V2**
```mermaid
flowchart LR
    subgraph Context["Lazy-on-Demand Context & Call Pipeline"]
        VPC["AWS VPC Calls -> S3"] --> FSM["PENDING -> IN_PROGRESS -> DONE"]
        FSM -->|"Dashboard Open: Parallel Fan-Out<br/>Off-Peak: Nightly Cron"| MQ["RabbitMQ + Celery + Redis SET NX EX<br/>(Single-Flight Profile Debouncing)"]
        MQ --> PROF["Customer Profile"]
    end

    subgraph BOM["AI BOM Platform & Soft-Reservation Holds"]
        U["Planners / Leadership"] -->|"SSE astream"| SUP["LangGraph Supervisor + 3-Day Sliding Redis HITL"]
        SUP <-->|"Service-Boundary Tool APIs"| BE["Main Backend Service"]
        BE --> PG["Paginated pgvector (HNSW) + Daily Material Graph"]
        BE --> INV["3-Day Redis TTL Soft Holds (DB - Redis_held)"]
        BE --> PROF
        EDIT["Mandatory-Reason Human Edits"] -->|"Daily AI Consolidation"| INS["ConsolidatedInsights"] --> SUP
    end

    subgraph SQL["Autonomous SQL Analyst V2"]
        SUP2["9 Semantic YAML Schemas"] --> G["Planner -> Executor -> Validator -> Synthesizer"] --> SBX["Non-Root DinD Python Sandbox"]
    end
```

**2. Yulu — Fleet-Scoped RBAC, Composable Coupon Engine & Athena Rollups**
```mermaid
flowchart LR
    Apps["Ops / Inventory / Yuzen / Franchise Apps"] --> Auth["Node.js RBAC Middleware (JWT Fleet Claims)"]
    Auth <-->|"TTL + Write-Around Invalidation"| Cache["Redis Cache"]
    Auth --> Core["DeX B2B Billing & Composable Coupon Engine (15% -> 8% Burn)"]
    Core --> DB["Production MySQL"]
    S3["S3 Data Lake"] -->|"Athena Pre-Aggregation Crons"| Rollup["Indexed MySQL Rollup Tables"]
```

#### Public Java 21 Concurrent Systems & LLD (3 Top-Coverage Repos · 157 JUnit 5 Tests)
| System | Core Focus | Tests |
| :--- | :--- | :--- |
| [`ParkingLotLLDDesign`](https://github.com/aniagra119/ParkingLotLLDDesign) | Multi-floor allocation, slab pricing, Decorator amenities & SQL DDL | 70 JUnit 5 |
| [`RestaurantLLDDesign`](https://github.com/aniagra119/RestaurantLLDDesign) | POS state machine, KDS Observer event bus, split-payment & SQL DDL | 52 JUnit 5 |
| [`ElevatorLLDDesign`](https://github.com/aniagra119/ElevatorLLDDesign) | Multi-car LOOK/SCAN scheduling (`ConcurrentSkipListSet`) & safety states | 35 JUnit 5 |

📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/anirudh119/) · [LeetCode (1,300+ total DSA/SQL across Scaler & LeetCode)](https://leetcode.com/u/Anirudh119/)
