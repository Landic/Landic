# Danylo Volkov

**AI Python Engineer** · 5 years building Python APIs and event-driven services for conversational AI and e-commerce

[![Email](https://img.shields.io/badge/Email-danylo.volkovv%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:danylo.volkovv@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE)

---

### About

I design backend services that connect AI agents and business systems, and keep running when those systems fail. My recent work covers agent tool execution, conversation state and secure integrations, built with FastAPI, Django and PostgreSQL. I own what I ship: profiling, tests, observability, releases and incident runbooks.

### What I work on

- **AI agents in production:** LangChain / LangGraph agents calling real business systems through controlled, permission-checked tools; RAG on pgvector
- **Reliable integrations:** idempotency, retries, checkpointed jobs, reconciliation of ambiguous external responses
- **Performance:** query profiling, indexing, connection pooling, caching, bounded async fan-out
- **Delivery:** Docker, Kubernetes, Terraform, CI/CD, OpenTelemetry

### Experience

**Parloa** — AI Python Engineer · *Sep 2024 – present*
Customer-service AI platform. Owned Python tool gateways, conversation metadata and business-system integrations.
- Tool-gateway p95 latency **1,180 → 360 ms**
- Failed-connector replay time **93 → 34 min**
- Invalid tool-action attempts **2.4% → 0.6%**

**Zalando** — Python Engineer · *Aug 2021 – Aug 2024*
Catalog and search integrations for the Zalando Fashion Store.
- Catalog-search API p95 latency **620 → 210 ms**
- Feed reconciliation time **86 → 37 min**
- Kafka catalog event processing with version guards and S3 snapshots for replay

### Tech stack

| Area | Tools |
|---|---|
| **Python** | FastAPI · Django / DRF · Flask · asyncio · Pydantic · SQLAlchemy · Alembic |
| **AI** | LangChain · LangGraph · OpenAI API · Anthropic API · RAG · Embeddings · pgvector |
| **Data** | PostgreSQL · MySQL · MongoDB · Redis · Amazon S3 |
| **Async & messaging** | Celery · RabbitMQ · Kafka |
| **Cloud & DevOps** | AWS (Lambda, EKS, S3) · Docker · Kubernetes · Terraform · GitHub Actions |
| **Quality & operations** | pytest · contract testing · OpenTelemetry · Prometheus |

### Featured projects

| Project | Description | Stack |
|---|---|---|
| [**TaskWave**](https://github.com/Landic/TaskWave) | Real-time kanban board: WebSockets, background jobs, full CI with e2e tests, production Docker setup behind nginx | FastAPI · PostgreSQL · Redis · ARQ · React · TypeScript |
| [**payload-cache-service**](https://github.com/Landic/payload-cache-service) | Idempotent FastAPI microservice with a transformation cache, race-condition handling and a CLI client | FastAPI · SQLAlchemy · Docker · pytest |
| [**short-url**](https://github.com/Landic/ShortUrl) | URL shortener on Clean Architecture: REST API, Razor Pages and an Angular client | ASP.NET Core · EF Core · Angular |

### Education

**B.Sc. in Computer Science**, Yuriy Fedkovych Chernivtsi National University · 2017 – 2021

🌍 English — C1
