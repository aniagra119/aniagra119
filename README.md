### Hi, I'm Anirudh Agrawal 👋

**Software Development Engineer — Backend & Distributed Systems** in Bengaluru | **IIT Roorkee '20** | **ex-Meragi**, **ex-Yulu (SDE II)**

`Python (3.11/3.12)` · `Java 21` · `TypeScript` · `FastAPI` · `Django 4.2/DRF` · `Node.js` · `Spring Boot 3.x` · `WebSockets` · `WebRTC` · `LangGraph` · `PostgreSQL (pgvector HNSW)` · `MySQL` · `SQLite` · `DynamoDB` · `Redis` · `Celery` · `Docker` · `AWS (S3, CloudFront, Lambda, CloudWatch, Athena)` · `GCP` · `Terraform` · `OIDC / SSM` · `Caddy` · `GitHub Actions` · `pytest` · `JUnit 5`

#### Featured Live Flagship — 🎲 [MeepleTable](https://github.com/aniagra119/meepletable)
**[Live App](https://rollnight.duckdns.org)** · **[Source](https://github.com/aniagra119/meepletable)** · **[LLD & HLD](https://github.com/aniagra119/meepletable/blob/main/docs/LLD.md)** · **[Multi-Cloud Architecture & Zero-SSH CI/CD](https://github.com/aniagra119/meepletable/blob/main/docs/DEPLOYMENT.md)**

Zero-friction, mobile-first online board game arena (**8 complete playable games**: *Century: Spice Road, Wingspan, Decrypto, Faraway, Classic Art, Skull King, Jungo, Dixit*) built as a strict unidirectional TypeScript monorepo (`pnpm`, Node 22+, React 19 PWA, Fastify 5, `ws`, `node:sqlite`).
- **Deterministic Plugin Engine:** Pure `GameDefinition` contract, Mulberry32 `SeededRNG`, unified sequential/simultaneous turn model (`getActivePlayers`), zero-cheat **Tactical / Chill bot AI**, and undo locked automatically once hidden information is revealed.
- **P2P WebRTC Voice Chat (Table / Team / 1-on-1):** Isolated Control Plane (`VoiceSignalingService` enforcing `table`, `team:white`/`team:black`, and canonical `dm:<idA>:<idB>` ACLs, active-socket tab ownership, team-switch auto-eviction, authenticated `no-store` ICE config, SDP/ICE payload bounds & dedicated signal rate limit) + zero-React DI `WebRtcMeshManager` (locale-independent W3C Perfect Negotiation, per-peer FIFO `signalQueue`, trickle ICE buffering) + `VoiceAudioEngine` (`GainNode` `0–150%` mixer with iOS muted-anchor fix, 10 Hz RMS VAD, **0 server media egress**).
- **Real-Time Hardening & Dual-Tier Persistence:** First-frame WS `auth`, strict CORS/CSP (`media-src blob: mediastream:`), graceful `SIGTERM` (`server_restarting` + WAL checkpoint), per-room mutexes (`withLock` + idle eviction), atomic `BEGIN IMMEDIATE` SQLite WAL + optimistic `version` CAS, single-read `maskState` broadcast projection, dead-socket reaping, vote-out / step-out / reclaim / offline host claim, manual close (`room_closed`) + auto-cleanup janitor, switch-game standings, and **DynamoDB Provisioned cold match archive** backing permanent `/match/:matchId` scoreboards.
- **~₹1/mo Always-Free Multi-Cloud Platform & Zero-SSH CI/CD:** **GCP Always Free `e2-micro`** compute (slim `server-runner` API/WS/signaling container + Caddy 2 edge, **port `22/tcp` closed**) paired with **AWS Always Free** services — **CloudFront + private S3 (OAC SigV4)** serving 100% of JS/CSS/`/art/*`/`/sfx/*` (immutable path versioning), daily SQLite `.backup` uploads triggering a Python 3.12 **Lambda `PRAGMA integrity_check` verifier**, EventBridge 5m Node.js 22 **synthetic canary Lambda** + CloudWatch Logs/Alarms/SNS, **Terraform IaC** (`deploy/infra/`), decoupled **`deploy-web`** / **`deploy-server`** pipelines via **immutable GitHub OIDC + AWS SSM Hybrid** with automatic `:previous` rollback.

```mermaid
flowchart LR
    WEB["React 19 PWA<br/>(Lazy Game Chunks)"] -->|"HTTPS /assets /art /sfx"| CF["CloudFront CDN (OAC)<br/>+ Private S3 Bucket"]
    WEB <-->|"WebRTC P2P Audio<br/>(STUN/TURN, 0 Server Egress)"| PEER["Other Players"]
    WEB <-->|"HTTPS / WSS"| CADDY["GCP e2-micro + Caddy 2<br/>(Port 22 Closed)"]
    CADDY <--> SRV["Fastify 5 + WsHub<br/>(maskState + VoiceSignaling)"]
    SRV --> DB["SQLite WAL (Hot CAS)<br/>+ DynamoDB Cold Archive"]
    SRV --> CW["CloudWatch Logs/Alarms<br/>Lambda Canary & Verifier"]
    GH["GitHub Actions (OIDC)<br/>(deploy-web + deploy-server)"] -->|"SSM Hybrid<br/>Hot .backup + Rollback"| SRV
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

#### Public Java 21 Concurrent Systems & LLD (3 Public Systems)
| System | Core Focus | Verification |
| :--- | :--- | :--- |
| [`ParkingLotLLDDesign`](https://github.com/aniagra119/ParkingLotLLDDesign) | Multi-floor allocation, slab pricing, Decorator amenities & SQL DDL | JUnit 5 concurrency & unit suite |
| [`RestaurantLLDDesign`](https://github.com/aniagra119/RestaurantLLDDesign) | POS state machine, KDS Observer event bus, split-payment & SQL DDL | JUnit 5 state-machine & event bus |
| [`ElevatorLLDDesign`](https://github.com/aniagra119/ElevatorLLDDesign) | Multi-car LOOK/SCAN scheduling (`ConcurrentSkipListSet`) & safety states | JUnit 5 multi-car scheduler |

📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/anirudh119/) · [LeetCode (1,300+ total DSA/SQL across Scaler & LeetCode)](https://leetcode.com/u/Anirudh119/)
