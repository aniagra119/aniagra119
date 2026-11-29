### Hi, I'm Anirudh Agrawal 👋

**Software Development Engineer — Backend & Distributed Systems** in Bengaluru | **IIT Roorkee '20** | **ex-Meragi**, **ex-Yulu (SDE II)**

I design and build production backend services, multi-tenant authorization/data platforms, and agentic AI systems in **Python (FastAPI / Django)**, **Java 21 (Spring Boot)**, and **Node.js**.

#### What I've Built in Production
- **Backend & Production AI Systems (Meragi Celebrations):**
  - Built an autonomous **NL-to-SQL & Python Analytics Agent** in `FastAPI` + `LangGraph` (*Planner → Executor → Validator → Synthesizer* over 9 semantic YAML schemas) with a non-root **Docker-in-Docker** sandbox, real-time **SSE streaming** (`graph.astream`), and `Redis` multi-turn sessions for leadership analytics.
  - Shipped a production **AI Bill of Materials (BOM) Platform** with a **Supervisor-routed 4-worker copilot**, service-boundary tool APIs serving **attribute-filtered paginated `pgvector` HNSW** search (768-dim Gemini embeddings) and a daily finalized-project **material usage graph**, **3-day sliding-TTL Redis HITL** (daily Firebase cold backup), **3-day Redis TTL soft-reservation inventory holds** (`available = DB - Redis_held`), and mandatory-reason human dashboard edits consolidated daily into agent learnings.
  - Engineered a multi-modal **Customer Context & Call Transcription Pipeline** (AWS VPC telephony → `S3` → `PENDING → IN_PROGRESS → DONE` idempotent state machine), shifting from eager to **lazy on-demand parallel fan-out** on dashboard open plus nightly batch drain, serialized via **RabbitMQ/Celery** single-flight debouncing and **Redis `SET NX EX`** locks.
  - Built a customer-facing **WhatsApp AI sales agent** (`wwebjs` → `wuzapi`) with an **async burst debouncer** (LRU webhook idempotency, jittered `asyncio.Task` coalescing, per-chat `in_flight` guards), `django-rest-knox` multi-device **2FA/OTP & field-level PII masking**, deterministic Purchase Order locking across 5 financial/tax models, and **Uber H3** spatial indexing.
- **Multi-Tenant Platform, Rule Engines & Data Pipelines (Yulu Bikes):**
  - Built a centralized **Node.js RBAC service** with `Redis` caching across internal ops, inventory, and field-ops (Yuzen) apps; extended it with **fleet-scoped multi-tenant isolation** (`JWT` fleet claims + TTL `Redis` cache with write-around invalidation) and launched on-site in **Indore** (replicated across **20–30 cities**).
  - Re-architected a flat legacy `coupons` table into a normalized, metadata-driven **Coupon & Rule Engine** (*services, benefits, coupon- and benefit-scoped constraints*) across ops, coupon service, and customer app—enabling zero-deploy cohort targeting & caps that helped cut promotional burn from **15% → 8%**.
  - Split the external **Yulu DeX** corporate backend (~60% revenue) from internal admin services, remediated an IDOR flaw (`corp_id` bound into signed tokens + `sessionStorage` tab isolation), built a prorated/prepaid B2B billing cron, and built **Amazon Athena → MySQL** pre-aggregation crons eliminating live 100K+-row dashboard scans.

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

#### Core Stack
`Python (3.11/3.12)` · `Java 21` · `TypeScript` · `FastAPI` · `Django 4.2/DRF` · `Node.js` · `Spring Boot 3.x` · `LangGraph` · `PostgreSQL (pgvector HNSW)` · `MySQL` · `Redis` · `Celery` · `Docker` · `AWS (S3, EC2, Athena)` · `pytest` · `JUnit 5`

#### Public Java 21 Concurrent LLD & Systems Practice (7 Repos · 241 JUnit 5 Tests)
| System | Core Focus | Tests |
| :--- | :--- | :--- |
| [`QuickCommerceLLDDesign`](https://github.com/aniagra119/QuickCommerceLLDDesign) | Geospatial rider dispatch, GPS ping ingestion, atomic inventory reservation | 16 JUnit 5 |
| [`BookMyShowLLDDesign`](https://github.com/aniagra119/BookMyShowLLDDesign) | Seat-lock TTL concurrency, show-seat state machine & dynamic pricing | 15 JUnit 5 |
| [`UdemyLLDDesign`](https://github.com/aniagra119/UdemyLLDDesign) | 10 cohesive GoF patterns (Composite, State, Chain, Adapter, Command) | 41 JUnit 5 |
| [`RestaurantLLDDesign`](https://github.com/aniagra119/RestaurantLLDDesign) | POS state machine, KDS Observer event bus, split-payment & SQL DDL | 52 JUnit 5 |
| [`ParkingLotLLDDesign`](https://github.com/aniagra119/ParkingLotLLDDesign) | Multi-floor allocation, slab pricing, Decorator amenities & SQL DDL | 70 JUnit 5 |
| [`ElevatorLLDDesign`](https://github.com/aniagra119/ElevatorLLDDesign) | Multi-car LOOK/SCAN scheduling (`ConcurrentSkipListSet`) & safety states | 35 JUnit 5 |
| [`ChessLLDDesign`](https://github.com/aniagra119/ChessLLDDesign) | 64-bit bitboard move masks & game state machine | 12 JUnit 5 |

📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/anirudh119/) · [LeetCode (950+ total DSA/SQL across Scaler & LeetCode)](https://leetcode.com/u/Anirudh119/)
