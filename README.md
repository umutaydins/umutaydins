<!-- ==================== HEADER ==================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Hi,%20I'm%20Umut&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Java%20%E2%80%A2%20Spring%20Boot%20%E2%80%A2%20Backend%20Engineering&descAlignY=58&descSize=18&animation=fadeIn" width="100%" />

<a href="https://github.com/umutaydins">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=900&color=36BCF7&center=true&vCenter=true&width=680&lines=%40Transactional+public+void+buildBackends()+%7B+%7D;Event-driven+systems+with+RabbitMQ+%26+Kafka;REST+APIs+%E2%80%A2+Messaging+%E2%80%A2+Data+consistency;Python+%2B+FastAPI+async+services;Designing+systems+that+fail+gracefully;Road+to+Software+Architect+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=umutaydins&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="profile views" />
<img src="https://img.shields.io/badge/Focus-Backend-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="focus" />
<img src="https://img.shields.io/badge/📍-İzmir,%20Türkiye-2c5364?style=for-the-badge" alt="location" />

</div>

---

## 👨‍💻 About Me

```http
GET /api/v1/developers/umut HTTP/1.1
Host: github.com
Accept: application/json
```

```json
{
  "name": "Umut",
  "role": "Backend Developer",
  "location": "İzmir, Türkiye",
  "primaryStack": ["Java", "Spring Boot", "Python", "FastAPI", "PostgreSQL", "Redis", "RabbitMQ", "Kafka"],
  "interests": ["Distributed systems", "Event-driven architecture", "Database internals"],
  "currentlyLearning": [
    "Microservice architecture",
    "Transactions & isolation levels",
    "Distributed data patterns"
  ],
  "goal": "Software Architect",
  "status": 200
}
```

- ☕ I build **Java / Spring Boot** backends — clean APIs, clear layers, boring-in-a-good-way code
- 🐍 I also build **Python / FastAPI** services with async workers for sync and background jobs
- 📨 I like **message-driven systems** — RabbitMQ, Kafka, and knowing when to choose which
- 🗄️ I care about **data consistency**: transaction boundaries, idempotency, clean schemas
- 🧪 I prefer tests that hit **real dependencies** over mocks wherever it makes sense
- 🧱 Going deep into **software architecture**, **microservices** and **database internals**

---

## 🏗️ How I Like to Build Backends

```mermaid
flowchart LR
    CLIENT["📱 Client<br/>Web / Mobile"] -->|"HTTPS / JSON"| API

    subgraph App["☕ Spring Boot Application"]
        API["REST API<br/>Controllers + Validation"]
        SVC["Service Layer<br/>@Transactional"]
        REPO["Repositories"]
        PUB["Event<br/>Publisher"]
        CONS["Event<br/>Consumers"]
    end

    API --> SVC
    SVC --> REPO
    SVC -->|"read-through"| CACHE[("⚡ Redis")]
    REPO <--> DB[("🗄️ PostgreSQL")]
    SVC --> PUB
    PUB -->|"domain events"| MQ[("📨 Broker<br/>RabbitMQ / Kafka")]
    MQ --> CONS
    CONS --> SVC
    MQ --> OTHER["🔔 Other Services<br/>Notifications · Analytics"]
```

### ⚡ Reliable Event Processing

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant Q as 📨 Broker
    participant C as Consumer
    participant S as Service
    participant D as 🗄️ DB

    P->>Q: publish(OrderPlaced)
    Q->>C: deliver
    C->>S: handle(event)
    S->>D: already processed? (idempotency check)
    alt new event
        S->>D: BEGIN → update state + store event id → COMMIT
        C-->>Q: ack
    else duplicate
        C-->>Q: ack (skip)
    end
    Note over C,Q: on failure → retry with backoff, then dead-letter
```

---

## 🛠️ Backend Toolbox

<!-- Keep only what you can talk about in an interview — remove any badge that doesn't fit. -->

<div align="center">

**☕ Languages & Frameworks**

<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Modulith-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
<img src="https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" />
<img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" />

**🐍 Python**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/SQLAlchemy_2-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
<img src="https://img.shields.io/badge/Alembic-6BA81E?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/httpx-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/arq_workers-DC382D?style=for-the-badge&logo=redis&logoColor=white" />

**🗄️ Databases & Caching**

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />

**📨 Messaging & Streaming**

<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" />
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" />

**🔗 APIs**

<img src="https://img.shields.io/badge/REST-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" />
<img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />

**🧪 Testing**

<img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white" />
<img src="https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logo=java&logoColor=white" />
<img src="https://img.shields.io/badge/Testcontainers-2E3440?style=for-the-badge&logo=testcontainers&logoColor=white" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" />

**🐳 Infrastructure**

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />

**🌐 Also touching**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />

</div>

---

## 🚀 Recent Projects

### 🏃 [trainsync](https://github.com/umutaydins/trainsync) — self-hosted training platform built on Strava

A multi-user app that keeps a continuously synced copy of every user's Strava history in PostgreSQL and serves it through a typed API. On top of that: gym programming, nutrition logging, a Next.js PWA and a Telegram coach.

```mermaid
flowchart LR
    STRAVA["🟧 Strava API"] -->|"webhook"| API

    subgraph Backend["🐍 Python Backend"]
        API["FastAPI<br/>REST API"]
        WORKER["arq Worker<br/>sync · backfill · retries"]
    end

    API -->|"store event,<br/>respond immediately"| DB[("🐘 PostgreSQL")]
    API -->|"enqueue"| REDIS[("⚡ Redis")]
    REDIS --> WORKER
    WORKER -->|"rate-limited client<br/>+ circuit breaker"| STRAVA
    WORKER -->|"idempotent upsert"| DB

    WEB["🌐 Next.js PWA<br/>(Vercel)"] -->|"HTTPS"| CADDY["Caddy<br/>Gateway"]
    CADDY --> API
    BOT["🤖 Telegram Bot"] --> API
    API -.->|"metrics"| PROM["📈 Prometheus"]
```

**Engineering highlights**
- 🚦 **Rate-limit-aware API client** — separate budgets for live sync vs. backfill, backoff with jitter, a circuit breaker, and token refresh guarded by a distributed lock
- 📥 **Non-blocking webhooks** — events are persisted and deduplicated first; the worker re-reads the current activity state, so duplicate or out-of-order events still converge
- 🔁 **Resumable backfill** with checkpoints, idempotent upserts and dead-letter retries
- 🔐 **Per-user data isolation**, invite-only accounts, account export & deletion
- 🧠 Optional **Claude integration** in the bot that answers questions using API data only

<p>
<img src="https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Telegram_Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white" />
</p>

---

### 🏢 Multi-Tenant SaaS Architecture &nbsp;`🔒 private` `🚧 in progress`

The architecture I use for my multi-tenant SaaS work:

```mermaid
flowchart LR
    FE["🌐 Frontends<br/>Next.js"] -->|"HTTPS + auth"| CORE

    subgraph CORE["🐍 Python Modular Monolith"]
        direction TB
        MW["Tenant Context<br/>Middleware"]
        MODS["Domain Modules<br/>(public interfaces only,<br/>no shared models)"]
        MW --> MODS
    end

    MODS -->|"SET app.tenant_id"| PG[("🐘 PostgreSQL<br/>row-level security")]
    MODS -->|"async jobs"| HEAVY["⚙️ Separate Service<br/>heavy / GPU workloads<br/>scaled on demand"]
```

- 🧱 **Modular monolith first** — strict module boundaries, one owning module per business rule; split into a service only when a workload truly differs
- 🔐 **Tenant isolation in the database** — every request sets a tenant context, PostgreSQL row-level security enforces it, so a missed `WHERE` can't leak data
- 🤝 **Explicit, revocable sharing** — data is invisible to other tenants unless it's shared on purpose
- 📜 **Contract rules** — no shared domain models across boundaries, backward-compatible contracts, no new queue or resilience pattern unless a task needs it
- 📚 **Docs-first** — requirements, decision records and diagrams live in the repo next to the code

---

### 🤖 Multi-Agent Dev Harness &nbsp;`🔒 private`

How I run AI coding agents like a small engineering team:

```mermaid
flowchart LR
    ME["📱 Me<br/>(Telegram)"] -->|"task"| LEAD["🧭 Lead Agent"]
    LEAD --> RES["🔎 Researcher"]
    LEAD --> BE["⚙️ Backend Dev"]
    LEAD --> FE["🎨 Frontend Dev"]
    BE --> QA["🧪 QA"]
    FE --> QA
    QA -->|"make verify ✅"| PR["🔀 Pull Request"]
    PR -->|"review & merge"| ME
    QA -.->|"lessons learned"| LEAD
```

- 🔀 Agents **only open PRs** — nothing merges without the `make verify` gate and my review
- 📝 **Lessons loop** — agents report what they learned, the lead curates a shared lessons file, QA flags repeated mistakes
- 🖥️ Runs unattended on an always-on machine, controlled from my phone

---

## 🧠 Backend Principles I Care About

| Concern | How I approach it |
|:--|:--|
| 🔁 **Duplicate messages** | Idempotent consumers — every event carries an id, processed ids are stored |
| 💥 **Failures** | Retries with backoff, dead-letter queues, no silent swallowing of errors |
| 🗄️ **Consistency** | Clear `@Transactional` boundaries, one aggregate per transaction where possible |
| 📨 **Queue vs. stream** | RabbitMQ for task/command routing, Kafka for high-volume, replayable streams |
| 📄 **Large result sets** | Keyset pagination over `OFFSET` for big tables |
| ⚡ **Read-heavy data** | Cache with a clear invalidation strategy — or don't cache |
| 🧪 **Tests** | Integration tests against real dependencies with Testcontainers |
| 🧱 **Modularity** | Modular monolith first, split into services only when there's a reason |

---

## 🗺️ Road to Software Architect

```diff
+ [done]     Spring Boot REST APIs & service layer design
+ [done]     Message-driven integration with RabbitMQ / Kafka
+ [done]     Relational modeling with PostgreSQL & MySQL, caching with Redis
+ [done]     Modular monolith with Spring Modulith
+ [done]     Async Python backend with FastAPI, SQLAlchemy & background workers
+ [done]     Resilient third-party API integration (rate limits, retries, circuit breaker)
! [learning] Transaction isolation levels & locking (MVCC, deadlocks)
! [learning] Multi-tenant SaaS architecture & row-level security
! [learning] Microservice architecture fundamentals
! [learning] Testing strategy in depth
- [next]     Outbox pattern & Saga for distributed transactions
- [next]     Domain-Driven Design
- [next]     Observability: metrics, tracing, structured logging
- [next]     Kubernetes
```

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=umutaydins&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=umutaydins&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=umutaydins&theme=tokyonight&hide_border=true" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=umutaydins&theme=tokyo-night&hide_border=true&area=true" />

</div>

---

## 🐍 Contribution Snake

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/umutaydins/umutaydins/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/umutaydins/umutaydins/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/umutaydins/umutaydins/output/github-snake.svg" />
</picture>
</div>

---

## 🤝 Connect

<div align="center">

<!-- TODO: replace the # links with your own LinkedIn profile and email -->
<a href="#"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="#"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/umutaydins"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

<!-- ==================== FOOTER ==================== -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" />
