# 👋 Hi, I'm Anthoni Campos

**Backend Software Engineer** focused on distributed systems, high-throughput APIs and applied AI.

[![Portfolio](https://img.shields.io/badge/Portfolio-anthoni--campos.vercel.app-000?style=for-the-badge&logo=vercel&logoColor=white)](https://anthoni-campos.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anthonicampos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anthonicampos)
[![Email](https://img.shields.io/badge/Email-anthonithomes%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anthonithomes@gmail.com)

Electrical Engineering student (Computer Engineering focus) at UFES (Federal University of Espírito Santo). I am driven by transforming complex business logic into efficient, resilient, and data-driven distributed systems.

Currently, I work developing backend solutions in production environments, designing API integrations, automating operational processes, and building high-scale architectures using **Node.js, NestJS, TypeScript, and Python**.

---

## 🚀 What I Do

- Design and build robust, high-throughput **REST APIs** and backend distributed architectures
- Implement **resilient payment integrations & Webhook ingestion engines** with strict idempotency
- Engineer asynchronous processing pipelines using **Message Brokers & Queues (BullMQ, Redis)**
- Create **automation workflows** and data pipelines (ETL)
- Implement **Applied AI solutions** (RAG, LLM integrations, AI Agents)
- Focus on clean architecture, ACID data consistency, and database performance tuning

---

## ⭐ Featured Projects

### ⚡ High-Throughput Payment Webhook Engine (2.3k+ req/s)
**Resilient, high-scale async payment webhook engine with dual-layer idempotency and fault recovery.**  
Engine designed to solve real-world payment gateway concurrency challenges, preventing double-spending and database starvation under heavy load bursts.
- **High Performance:** Sustained **+2,300 req/s** throughput and processed **80k+ requests with 0.00% error rate** under k6 spike testing.
- **Dual-Layer Idempotency:** Atomic Redis distributed locks (via Lua scripts) + PostgreSQL transactional row-level locks (`SELECT FOR UPDATE` & unique constraints).
- **Resilience & DLQ:** Automated Exponential Backoff retries, Dead Letter Queue (DLQ) routing for fatal failures, and administrative Replay APIs.
- **L7 Load Balancing:** Nginx reverse proxy (`least_conn`) balancing traffic across multi-replica NestJS producers and decoupled standalone worker consumers.
- **Tech Stack:** NestJS, TypeScript, BullMQ, Redis 7, PostgreSQL 16, Nginx, Docker Compose, k6.
- [🔗 View Repository](https://github.com/Campos1911/balanceamento-de-chamadas-e-fila-nestjs)

---

### 🧠 Second Brain Hub
**Modular platform for personal productivity, finances, workouts, nutrition, and task management.**  
A full-stack ecosystem with separated domain modules unified under a single robust architecture: recurring financial transactions, active workout sessions with progression charts, and task prioritization.
- **Tech Stack:** NestJS, TypeScript, Prisma, PostgreSQL, Next.js, React Query, Zustand, Docker, GitHub Actions.
- [🔗 View Repository](https://github.com/Campos1911/my-second-brain-backend) · [🚀 Live Demo](https://my-second-brain-frontend.vercel.app)

---

### 🤖 Enterprise NestJS Backend + MCP Server
**Production-grade REST API with an integrated Model Context Protocol server for AI agents.**
Exposes business logic to Claude Desktop, Cursor and Windsurf over stdio, with strict multi-tenant isolation, JWT authentication, rate limiting, sanitization and an automated security E2E suite.
- **Tech Stack:** NestJS 12, Node.js 24, TypeScript, Prisma 7, SQLite, MCP SDK, Zod, Docker.
- [🔗 View Repository](https://github.com/Campos1911/mcp-backend)

---

### 📍 Rotas Vix — Geolocation & Community API
**Collaborative map API for temporary events, points of interest and urban routes.**
Passwordless OTP authentication over HTTP-only cookies, geospatial radius search with the Haversine formula, community voting/moderation, and OpenAPI documentation.
- **Tech Stack:** NestJS, TypeScript, Prisma, SQLite, Nodemailer, Swagger.
- [🔗 View Repository](https://github.com/Campos1911/rotas-vix-backend)

---

### 🛡️ ARP MITM Lab
**Educational ARP spoofing / Man-in-the-Middle lab built on raw sockets.**  
Ethernet and ARP frames are assembled byte by byte in Python (no Scapy), with an isolated Docker bridge, automatic ARP table restoration, and full technical documentation.
- **Tech Stack:** Python, `AF_PACKET` raw sockets, Docker, tcpdump.
- [🔗 View Repository](https://github.com/Campos1911/arp-mitm-lab)

---

## 💻 Other Repositories of Interest
- **[MCP Weather Server (study project)](https://github.com/Campos1911/mcp-clima-exemplo):** Reference MCP server in TypeScript to learn the protocol hands-on (Tools, Resources, Prompts), with stdio/HTTP Streamable transports, JSON-RPC validation, cache/timeout, offline fixtures and 107 tests (spec + TDD).
- **[Smart Lead Triage API](https://github.com/Campos1911/smart-lead-triage-backend):** NestJS + Google Gemini API that turns unstructured leads into structured business insights.
- **[Scalable NestJS Boilerplate](https://github.com/Campos1911/template-nest-js-backend):** API + worker template with queues, JWT authentication and background email processing.
- **[Portfolio Website](https://github.com/Campos1911/anthoni-campos-frontend):** Source code of my personal portfolio — [live here](https://anthoni-campos.vercel.app).

---

## 🛠 Tech Stack

**Backend & Architecture:** Node.js, NestJS, TypeScript, Python (FastAPI/Flask), Distributed Systems, Microservices  
**Message Brokers & Queues:** BullMQ, Redis, RabbitMQ  
**Databases & Storage:** PostgreSQL, Redis, MongoDB, Supabase, SQLite, Prisma, TypeORM  
**DevOps & Infrastructure:** Docker & Docker Compose, Nginx (Load Balancing), GCP, Linux, CI/CD (GitHub Actions)  
**Testing & Benchmarking:** k6 (Load & Stress Testing), Jest, Supertest  
**Automation & AI:** n8n, OpenAI API, Google Gemini API, RAG Pipelines  
**Frontend (Support):** Next.js, React, TailwindCSS  

---

## 🌐 Let's Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/anthonicampos)

⭐ Feel free to explore my repositories — feedback and technical discussions are always welcome!
