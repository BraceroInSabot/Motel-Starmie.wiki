Nov 16, 2026 · @BraceroInSabot

> **Scope:** technical expectations per release phase. Business rules are **not** defined here; they come only from the user stories (US-01 to US-24). Sources: `docs/Tools.md` and `docs/Techinal Specs.md`. A phase changes only when the project owner asks.

## Overview

|  | V1 — Foundation | V2 — Cloud & Automation | V3 — Observability & Hardening |
| --- | --- | --- | --- |
| Status | **Current** | Next | Last |
| Objective | A complete, tested PMS running in Docker | Automated delivery and scalable cloud runtime | Proactive monitoring and continuously verified API security |
| Added stack | Python, Django, Poetry, PostgreSQL, Docker, pytest, JS, React, TS, MantineUI (+ Stripe, Channels, RabbitMQ as channel layer, cron, WeasyPrint) | CI/CD, Kubernetes, Terraform, AWS, RabbitMQ (full use), VPS deploy | Zabbix, Prometheus, API hardening tests in CI/CD |
| Main value | Business delivered with correctness | Reliability of releases and operations | Visibility and security assurance |

## V1 — Foundation (current)

### Objective

Deliver every user story (US-01 to US-24) as a working, tested system following SOLID, Clean Code, Clean Architecture and REST, runnable locally with `docker-compose`.

### Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Django + DRF, Poetry, Django Channels (WebSockets), cron (scheduled jobs), WeasyPrint (PDFs), Stripe API |
| Front end | JavaScript, TypeScript, React, MantineUI, Stripe Elements, i18next (EN/FR) |
| Data & infra | PostgreSQL 16, Docker / docker-compose, Terraform, RabbitMQ (**only** as the Channels layer), nginx, Mailpit and Stripe CLI (dev only) |
| Quality | pytest, ruff, mypy, import-linter, ESLint, Prettier, Vitest |

### Expectations / Definition of done for the phase

- All user stories implemented, each acceptance scenario covered by an automated test.
- Coverage: **95%** domain/application, **85%** backend overall, **75%** front end.
- `/api/v1` REST conventions applied (RFC 9457 errors, pagination, idempotency keys, optimistic locking).
- Background work via cron + outbox tables (no task framework).
- `make check` passes locally and its output is attached to each Pull Request (no CI yet).
- OpenAPI schema, GitHub Wiki, ADRs and CHANGELOG kept up to date.
- Files stored on the local `media` volume through Django's storage API.

### Value added

- **Business value:** the motel can sell, operate and report on rooms end to end.
- **Correctness:** money in `Decimal`, DST-safe scheduling, idempotent payments, double-entry ledger.
- **Maintainability:** layered modules with enforced import rules make V2/V3 changes local (e.g., storage or queue swaps without touching the domain).

## V2 — Cloud & Automation

### Objective

Move from a locally verified system to an automatically built, tested and deployed system running on cloud infrastructure, with asynchronous processing on message queues.

### Stack added (V1 +)

| Technology | Expected use |
| --- | --- |
| CI/CD | Pipeline running `make check` (lint, types, tests, coverage gates) on every PR, then building images and deploying |
| Kubernetes | Orchestration of backend, scheduler, front end and workers; scaling and self-healing |
| AWS | Managed cloud resources (e.g., S3 for media — only a storage setting change, per the spec; SES already chosen for email) |
| RabbitMQ (full use) | Message queues for background work (emails, retries, refunds), beyond the Channels layer |
| VPS deploy (contabo) | Production deployment target |

### Expectations

- No merge without a green pipeline; the manual `make check` evidence is replaced by CI.
- Repeatable, versioned deployments (container images, manifests).
- Background jobs consumed from queues with retries and dead-lettering instead of cron-polled tables, keeping the outbox guarantee.
- Media and backups stored off-server.
- Domain and application layers unchanged; only infrastructure adapters change.

### Value added

- **Release reliability:** every change is verified the same way before reaching production.
- **Scalability & resilience:** workloads scale independently; failures restart automatically.
- **Faster feedback:** shorter time from PR to deploy.
- **Decoupling:** slow or failing external services (Stripe, email) no longer depend on cron cycles.

## V3 — Observability & Hardening

### Objective

Make the running system observable and continuously prove that the APIs resist attacks, as part of the delivery pipeline.

### Stack added (V2 +)

| Technology | Expected use |
| --- | --- |
| Zabbix | Infrastructure and service monitoring, alerts (hosts, containers, PostgreSQL, RabbitMQ) |
| Prometheus | Monitoring (see open question below) |
| API hardening tests in CI/CD | Automated security checks of the REST API on every pipeline run (auth, permissions/property scope, input validation, rate limits, headers, dependency scanning) |

### Expectations

- Dashboards and alerts for availability, latency (e.g., the 1.5 s rule of US-10), queue depth and job failures (Night Audit, refunds, emails).
- A failed hardening test blocks the deployment, just like a failed unit test.
- Incidents traceable through `trace_id` from error to log to metric.

### Value added

- **Proactive operations:** problems are detected before guests or staff report them.
- **Security assurance:** API protection is verified continuously, not only at review time.
- **Auditability:** evidence of uptime and security for the business and for compliance.
