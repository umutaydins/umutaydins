<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi,%20I'm%20Umut&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%E2%80%A2%20Java%20%E2%80%A2%20Python&descAlignY=58&descSize=18&animation=fadeIn" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=900&color=36BCF7&center=true&vCenter=true&width=600&lines=Java+%2B+Spring+Boot+%E2%80%A2+Python+%2B+FastAPI;Event-driven+systems+with+RabbitMQ+%26+Kafka;Road+to+Software+Architect+%F0%9F%9A%80" alt="Typing SVG" />

</div>

## 👨‍💻 About Me

```json
{
  "role": "Backend Developer",
  "location": "İzmir, Türkiye",
  "stack": ["Java", "Spring Boot", "Python", "FastAPI", "PostgreSQL", "Redis", "RabbitMQ", "Kafka"],
  "learning": ["Microservice architecture", "Transactions & isolation levels"],
  "goal": "Software Architect"
}
```

## 🛠️ Tech Stack

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" /> <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/JUnit5-25A162?style=flat-square&logo=junit5&logoColor=white" /> <img src="https://img.shields.io/badge/Testcontainers-2E3440?style=flat-square&logo=testcontainers&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />

## 🚀 Recent Projects

### 🏃 [trainsync](https://github.com/umutaydins/trainsync)
Self-hosted, multi-user training platform that keeps each user's Strava history synced in PostgreSQL.

```mermaid
flowchart LR
    STRAVA["Strava"] -->|"webhook"| API["FastAPI"]
    API --> DB[("PostgreSQL")]
    API -->|"enqueue"| Q[("Redis")]
    Q --> W["Worker"]
    W -->|"rate-limited sync"| STRAVA
    W -->|"idempotent upsert"| DB
```

- Webhooks are stored and acknowledged instantly; a worker does the sync, so duplicate or out-of-order events still converge
- Rate-limit-aware client with backoff, circuit breaker and resumable backfill

### 🏢 Multi-Tenant SaaS Architecture &nbsp;`private` `in progress`

```mermaid
flowchart LR
    FE["Next.js"] --> CORE["Python<br/>Modular Monolith"]
    CORE -->|"tenant context"| PG[("PostgreSQL<br/>row-level security")]
    CORE -->|"async jobs"| HEAVY["Separate service<br/>for heavy workloads"]
```

- Modular monolith first; split into a service only when a workload truly differs
- Tenant isolation enforced in the database with row-level security

### 🤖 Multi-Agent Dev Harness &nbsp;`private`
A lead AI agent delegates to backend, frontend and QA agents; they only open PRs, gated by `make verify` and my review.

## 📊 Stats

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=umutaydins&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=umutaydins&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/umutaydins/umutaydins/output/github-snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/umutaydins/umutaydins/output/github-snake.svg" />
</picture>

</div>

## 🤝 Connect

<!-- TODO: replace the # links with your LinkedIn profile and email -->
<a href="#"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="#"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
