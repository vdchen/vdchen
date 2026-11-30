# Hi, I'm Vlad!

**Python Backend Engineer | Distributed Systems & AI Automation**

*Berlin, Germany*

I build high-integrity Python backend systems and autonomous AI workflows. Combining a B.S. in Computer Science with hands-on software reliability engineering in Germany's automotive & power electronics sector, I bring a test-first mindset to clean, scalable production backends.

---

### Technical Expertise

* **Backend:** Python 3.12, Django 5, Django REST Framework, FastAPI, Flask-SocketIO
* **Asynchronous & Distributed:** Celery, Redis (Broker, Cache, Pub/Sub), Transactional Outbox, Idempotency Keys, Async/Await
* **Databases:** PostgreSQL (ACID row locking, `psycopg`, `asyncpg`), SQLAlchemy, Alembic, NoSQL
* **Cloud & DevOps:** Docker, Multi-Environment Docker Compose, Nginx, GitHub Actions (CI/CD + GHCR), AWS EC2, Azure
* **AI & Automation:** Multimodal LLM Pipelines (Gemini), Custom AI Agents, Webhook & Bot Workflows
* **Testing & Observability:** Pytest, `pytest-asyncio`, Playwright E2E, Prometheus, Structured JSON Logging, Ruff & Bandit

---

### Featured Projects

#### [DjangoAir ERP](https://github.com/vdchen/DjangoAir-ERP-system) — Containerized Airline Management ERP Backend
Production-grade airline booking, payment, and airport ground-operations platform built for concurrency and reliability.
* **Tech Stack:** Python 3.12, Django 5.2 LTS, DRF, PostgreSQL 16, Celery 5, Redis 7, Flask-SocketIO, Nginx, Docker.
* **Architecture:** Eliminates seat overselling via PostgreSQL `SELECT FOR UPDATE`, prevents dual-write drift with a Transactional Outbox + DLQ replay, and enforces `Idempotency-Key` deduplication and HMAC-SHA256 V2 replay-resistant webhooks.
* **Engineering Rigor:** 4 ADRs, ascending 3-tier staff RBAC, Prometheus metrics, `X-Request-ID` JSON logs, 90%+ backend coverage gate, Playwright E2E, and 4-stage `test`/`dev`/`staging`/`prod` CI/CD.

#### [Quittung](https://github.com/vdchen/Quittung) — AI-Native Receipt & Expense Pipeline
An asynchronous multimodal AI service transforming receipt photos and PDFs into structured Excel accounting reports via Telegram and REST.
* **Tech Stack:** FastAPI, Google Gemini 2.5 Flash, Celery, Redis, PostgreSQL (`asyncpg`), Aiogram.
* **Architecture:** Offloads multimodal LLM extraction to Celery workers, enforces Redis rate limiting and duplicate receipt detection, and handles corrupted images and encrypted PDFs gracefully.
* **Security:** Enforces REST access via `X-API-Key` and validates Telegram webhooks with `X-Telegram-Bot-Api-Secret-Token`.

#### [Authentication & Authorization API Service](https://github.com/vdchen/Authentication-Authorization-API-Service)
High-concurrency async authentication and session management service built with **FastAPI**, **PostgreSQL (`asyncpg`)**, **Redis**, and **`uvloop`**.
* **Focus:** Stateless JWT auth, `bcrypt` password hashing, Redis session revocation, and Pydantic v2 validation.

#### [DjangoWeatherReminder](https://github.com/vdchen/DjangoWeatherReminder)
Automated scheduled weather notification service using **Django 5**, **DRF**, **Celery**, **Redis**, **PostgreSQL**, and outbound **Webhooks**.
* **Focus:** JWT-authenticated city subscriptions, configurable 1–12h Celery scheduling, and decoupled webhook delivery.

#### [DjangoGramm](https://github.com/vdchen/DjangoGramm)
Full-stack social platform built with **Django 5**, **PostgreSQL**, **Django Signals**, and **Fetch API**.
* **Focus:** Multi-image uploads, dynamic hashtag slugging, automated profile provisioning, and asynchronous likes.

---

### Professional Background

* **Software Tester — Power Electronics** at **Bertrandt Technology Germany GmbH**
  * Contributing to safety-critical, high-reliability Power Electronics verification with a test-first engineering mindset.
  * **Previous Experience:** Systems Verification at **Philotech GmbH**.
* **Intensive Python Mentorship (Sep 2025 – Feb 2026)**
  * 6-month focused program covering FastAPI, Django, Celery/Redis async architectures, and Docker deployments on AWS EC2 & Azure.
* **Education**
  * **B.S. in Computer Science** — Prydniprovska State Academy of Civil Engineering and Architecture (Ukraine).
  * **Advanced Coursework (M.Sc. Informatik)** — BTU Cottbus-Senftenberg (Germany) *(Algorithms, Data Structures, Mathematical Optimization)*.
* **Languages:** **German (C2/DSH-3)**, English (C1), Ukrainian (Native), Russian (Native).

---

### Connect with me
* **LinkedIn:** [linkedin.com/in/vladislav-diachenko](https://linkedin.com/in/vladislav-diachenko)
* **Location:** Berlin / Remote
