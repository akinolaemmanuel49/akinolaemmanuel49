# Hi, I'm Abiodun 👋

**Backend-first software engineer** building secure, scalable systems in **Go** and **Python** — and shipping **TypeScript / React** frontends, CLIs, and browser extensions when a product calls for end-to-end ownership.

I care about clear system boundaries, cryptographic and tenant isolation, pragmatic SQL, and software that stays fast and maintainable under real production load.

---

## Selected Impact

- **Fintech & Payments Infrastructure (Omits Financial & Technology Inc.)**: Built and maintained backend workflows for cross-border FX pricing, automated treasury threshold alerting, KYC/AML compliance tracking.
- **95% Query Latency Reduction (Unboxd / Weddn)**: Cut back-office query times from ~4 minutes to ~10 seconds by introducing periodic precomputation with MongoDB aggregation pipelines.
- **Async Video Pipeline**: Engineered the upload, transcoding, and playback pipeline (Cloudflare Streams) powering a Stories feature used by thousands of daily users.
- **Multi-Product Backend & Storefront Systems (Unboxd & Zirro)**: Designed schemas, REST APIs, cross-service integrations, and configurable storefront architecture across four production products in Go (Fiber), TypeScript, React, and MongoDB.

---

## Featured Projects

| Project | What It Demonstrates | Stack |
| :--- | :--- | :--- |
| **[LockKeep](https://github.com/akinolaemmanuel49/lockkeep)**<br>[Personal](https://lockkeep-personal.vercel.app) · [Org](https://lockkeep-org.vercel.app) | Self-hosted secrets manager built as two products sharing one cryptographic core: a **Personal** zero-knowledge vault (web + Manifest V3 browser extension with inline autofill, client-side Argon2id & AES-256-GCM) and **Organizations** (team RBAC, HashiCorp-KV-style versioned secret paths with HKDF-SHA256, `lockkeep-ci` CLI + composite GitHub Action, audit logs). | Go, Gin, MongoDB, React 19, TypeScript, WXT (MV3) |
| **[Ọjà](https://github.com/akinolaemmanuel49/oja)**<br>[Admin](https://oja-app.onrender.com) · [Storefront](https://oja-storefront.onrender.com) | Multi-tenant e-commerce SaaS monorepo with PostgreSQL Row-Level Security (RLS) and hand-written SQL, **Storefront Studio v2** (drag-and-drop WYSIWYG designer), dual subdomain/path tenant routing, Paystack checkout, and tiered subscription quota enforcement. | Python, FastAPI, PostgreSQL (RLS), React, TypeScript |
| **[SketchStack](https://github.com/akinolaemmanuel49/sketchstack)** | Multi-language CLI and Web UI for scaffolding modular backend services across **Go**, **Python**, and **TypeScript** with checksum-tracked feature lifecycle management (`add` / `remove`), Docker setup, and one-command GitHub publishing. | Go, React, TypeScript, Docker |
| **[URL Shortener](https://github.com/akinolaemmanuel49/URL-Shortener-Service)** | Full-stack link management platform with Base62 short codes, async PostgreSQL, Redis read-through caching, Auth0/JWT authentication, and click/geographic analytics. | Python, FastAPI, Next.js, PostgreSQL, Redis, Docker |

---

## How I Work

- **Security by default**: Zero-knowledge client-side crypto, Postgres RLS, HTTP-only sessions, RBAC/approval workflows, and structured audit trails.
- **Pragmatic data access**: Comfortable dropping down to hand-written SQL, `sqlc`/`pgx`, and tuned aggregation pipelines when ORMs get in the way.
- **Developer experience**: Makefile-driven local workflows, strict linting/type-checking, reproducible environments, and clean API contracts.

---

## Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Go, Python, TypeScript, JavaScript, SQL |
| **Backend** | Gin, Fiber, Chi, FastAPI, Flask, Django, REST, SSE |
| **Data** | PostgreSQL (RLS, `pgx`, `sqlc`, Alembic, `goose`), MongoDB, Redis, MySQL, SQLite |
| **Frontend & Client** | React, Next.js, Vite, Tailwind CSS, WXT (MV3 Extensions), Expo / React Native |
| **Infra & Tooling** | Docker, Docker Compose, Traefik, GitHub Actions, AWS S3, Cloudflare Streams, Paystack, RabbitMQ |

---

## Currently Exploring

Rust systems fundamentals, event-driven workflow automation, and interactive mobile game engines with React Native (Expo + Skia).

---

## Get in Touch

[📩 akinolaemmanuel49@gmail.com](mailto:akinolaemmanuel49@gmail.com) · [💼 LinkedIn](https://linkedin.com/in/akinola-emmanuel) · [🌐 Portfolio](https://akinola-abiodun.vercel.app)
