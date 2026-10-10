<div align="center">

# Mohammed Shaad N

**Backend Engineer · Distributed Systems · Microservices · AI Workflows**

*Building reliable backends, event-driven systems, and the infrastructure behind intelligent products.*

[![Portfolio](https://img.shields.io/badge/Portfolio-shaad.site-4F46E5?style=flat-square&logo=googlechrome&logoColor=white)](https://shaad.site)
[![GitHub](https://img.shields.io/badge/GitHub-shaad4-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shaad4)
![Open to Work](https://img.shields.io/badge/Open%20to%20Work-Backend%20%2F%20Full--Stack-0F6E56?style=flat-square)

📍 Kerala, India · Open to remote and full-time product engineering roles

</div>

---

### Hey, I'm Shaad 👋

I build the **backend systems that make SaaS products work**: APIs, authentication, multi-tenant data boundaries, asynchronous execution, and real-time features.

My journey started with **Django + DRF** and has expanded into **FastAPI microservices, Apache Kafka, gRPC, PostgreSQL, and AI-powered workflows**. I enjoy understanding how systems behave end to end — from a request entering an API gateway to a worker processing an event and persisting a reliable result.

**Right now:** Building [**Relay**](https://github.com/shaad4/relay-workflow-automation), a multi-tenant workflow automation platform, and developing its RAG/AI capabilities.

---

## 🚀 Featured Project — Relay

**Multi-Tenant · Event-Driven · AI Workflow Automation** · `Actively building`

[![View Relay](https://img.shields.io/badge/Explore-Relay%20Repository-4F46E5?style=flat-square&logo=github&logoColor=white)](https://github.com/shaad4/relay-workflow-automation)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

Relay lets teams model business processes as visual workflows triggered by webhooks, manual runs, or schedules. Its architecture separates **identity, workflow definitions, integrations, execution, actions, and knowledge retrieval** into focused services.

**A look at the execution path:**

```mermaid
flowchart LR
    W["External Webhook"] --> I["Integration Service"]
    I --> K[("Kafka<br/>workflow.triggered")]
    K --> E["Execution Service"]
    E -->|gRPC| F["Workflow Service"]
    E -->|gRPC| A["Action Service"]
    E -.->|RAG nodes| R["RAG Service"]
    A --> X["External APIs / Email / Payments"]
```

**What I've been engineering:**

- **Service boundaries:** FastAPI services with their own PostgreSQL data models; REST at the gateway, **gRPC + Protocol Buffers** for synchronous service calls, and **Kafka** for asynchronous events.
- **Identity and isolation:** Workspace-aware authentication, **JWT access/refresh tokens**, Argon2id password hashing, and ownership checks when resolving workflow resources.
- **Webhook-to-execution pipeline:** Tokenized webhook ingestion, optional secret verification, a `workflow.triggered` Kafka event, and consumption by the execution service.
- **Workflow engine:** Version-specific graph loading, node/edge traversal, condition and approval paths, and expression resolution such as `{{trigger.data.user.email}}`.
- **Connector execution:** An action registry for HTTP requests, email, and payment integrations, keeping external side effects behind dedicated connector interfaces.
- **Async persistence:** **SQLAlchemy 2**, async sessions, **Alembic migrations**, and PostgreSQL-backed service state.

**Currently developing:** Document ingestion, chunking, embeddings, and tenant-scoped retrieval using **RAG + pgvector**, alongside stronger execution reliability and observability.

> **Engineering focus:** Understand the full flow, preserve workspace boundaries, and make distributed execution easier to reason about and debug.

---

## 🌿 Another Project — Groven

**White-Label Multi-Tenant SaaS for Freelancers & Agencies**

[![View Groven](https://img.shields.io/badge/Explore-Groven%20Repository-0F6E56?style=flat-square&logo=github&logoColor=white)](https://github.com/shaad4/groven-platform)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

A client-management SaaS with branded subdomain portals, request tracking, live notifications, and real-time communication.

- **Multi-tenant identity:** One global user identity across portals, with membership-based roles and tenant-scoped access.
- **Backend structure:** Django REST Framework with a **service/repository layer** for clearer separation of HTTP, business logic, and persistence.
- **Real-time communication:** **Django Channels + WebSockets**, backed by Redis channel layers.
- **Background processing:** **Celery + Redis** for async work and scheduled tasks, with Docker-based deployment workflows.

---

## 🧰 Engineering Toolbox

**Backend & APIs**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-092E20?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square)

**Distributed Systems & Messaging**  
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square)
![Protobuf](https://img.shields.io/badge/Protocol%20Buffers-526E8C?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

**Data & AI**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)
![Alembic](https://img.shields.io/badge/Alembic-6C757D?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Learning%20%26%20Building-4F46E5?style=flat-square)

**Frontend, Infrastructure & Quality**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## 🧠 Problems I Like Working On

`API Design` · `Microservice Boundaries` · `Event-Driven Architecture` · `Workflow Orchestration` · `Multi-Tenancy` · `Authentication & Authorization` · `Async Python` · `Database Design` · `Distributed System Reliability` · `RAG`

**Beyond code:** 🥉 **3rd place — Codex Community Hackathon, Calicut** (my first hackathon).

---

## 📈 GitHub Contributions

[![Contribution activity](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shaad4&theme=github_dark)](https://github.com/shaad4)

![GitHub statistics](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=shaad4&theme=github_dark)
![Languages across repositories](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=shaad4&theme=github_dark)

<sub>These cards are generated by a third-party service from public GitHub activity; private contributions may not appear.</sub>

---

<div align="center">

**Interested in backend engineering, distributed systems, and building useful products?**

[**Portfolio**](https://shaad.site) · [**GitHub**](https://github.com/shaad4) · [**Relay**](https://github.com/shaad4/relay-workflow-automation) · [**Groven**](https://github.com/shaad4/groven-platform)

*Open to full-time backend and full-stack engineering opportunities.*

</div>
