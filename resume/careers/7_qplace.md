[Resume](../README.md) > QPLACE · [한국어](./7_qplace_kr.md)

# QPLACE

- 2025-04-22 ~ Present
- I design and build the customer website, internal CMS, and backend APIs for a commercial interior design platform, along with internal collaboration tools and infrastructure.

## Tech Stack

- **Backend & Data**: TypeScript, Hono, PostgreSQL, Kysely, Drizzle ORM, Valkey, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **Frontend & UI**: React 19, TanStack Router, TanStack Query, Tailwind CSS, Base UI, BlockNote, Yjs, Hocuspocus
- **Infra & Testing**: AWS, Docker Compose, GitLab EE, GitLab Runner, Vitest, Playwright, PGlite, Storybook

## Key Projects

### Internal Platform for Real-Time Document Collaboration and Workflow Automation

- **Period**: 2026-10 ~ Present
- **Role**: Led full-stack design, development, and deployment automation
- **Tech**: TypeScript, Hono, React 19, BlockNote, Yjs, Hocuspocus, PostgreSQL, pg-boss, Meilisearch, AWS
- **Details**:
  - Built a Hono API, standalone worker, and React 19 SPA/PWA in a TypeScript monorepo. The CRDT editor tracks synchronization and confirmed database saves separately.
  - Used one PostgreSQL transaction for document updates, metadata, and indexing jobs. Implemented asynchronous indexing with pg-boss and Meilisearch, retries from a dead-letter queue (DLQ), and database permission checks at search time.
  - Implemented Google OAuth and JWT authentication with refresh token rotation and reuse detection. Enforced role-based access control (RBAC) by organization and space, terminating live connections when access was revoked.
  - Shared schemas and idempotency keys across a document automation API and CLI for service accounts. Automated deployments and smoke tests through a CLI using AWS EC2, ECR, and SSM.
- **Impact**:
  - Delivered a single internal platform for collaborative editing, search, and document automation, from initial design through deployment.
  - Established automated unit tests and end-to-end tests across Chromium and WebKit.

### Shared Valkey Read Cache and Explicit Kysely Transactions

- **Period**: 2026-10 ~ 2026-12
- **Role**: Designed shared backend libraries and migrated service APIs
- **Tech**: TypeScript, Kysely, PostgreSQL, Valkey, `xFetch`
- **Details**:
  - Replaced implicit request-wide transaction middleware with explicit Kysely transactions in handlers and removed the old transaction API. Deferred cookie updates, cache changes, and external notifications until after a successful commit.
  - Built a cluster-compatible Valkey JSON cache with `xFetch` middleware for probabilistic early refresh. Stored each value, its regeneration cost, and its TTL atomically.
  - Invalidated entries on data changes and checked permissions on every request, including cache hits.
- **Impact**:
  - Prevented side effects from failed commits across authentication, customer, CMS, and media APIs.
  - Applied a common caching policy and regression tests for concurrency and failures to 80 read paths across the CMS and customer APIs.

### Migration to the v2 Platform and Retirement of the Legacy API

- **Period**: 2025-04 ~ 2026-10
- **Role**: Designed shared web, API, and testing frameworks, migrated services, and retired legacy infrastructure
- **Tech**: TypeScript, Hono, `hono-ssr`, PostgreSQL, PGlite
- **Details**:
  - Designed the v2 monorepo and built a Hono server-side rendering library (`hono-ssr`) and shared libraries for authentication, database access, and pagination.
  - Designed a shared `TestBed` to reuse authenticated client setup and PGlite test database initialization.
  - Maintained redirects and a compatibility proxy while migrating the customer site, internal CMS, and domain APIs. Identified legacy API consumers, verified compatibility, and moved them to v2.
- **Impact**:
  - Simplified operations and maintenance by retiring the legacy API server, its dedicated proxy, and the associated deployment configuration.
  - Standardized PGlite integration tests across service APIs.

### Asynchronous Search Indexing and Zero-Downtime Reindexing

- **Period**: 2026-08 ~ Present
- **Role**: Designed and implemented the shared search library, asynchronous consumer, and reindexing CLI
- **Tech**: TypeScript, Elasticsearch, PostgreSQL, BullMQ, Valkey
- **Details**:
  - Consolidated search clients and domain queries in a shared library and removed the PostgreSQL fallback for related content searches.
  - Moved indexing out of the API into a standalone BullMQ consumer.
  - Built a reindexing CLI that initializes index aliases, pins a snapshot, and checks activation conditions in Valkey before switching to a candidate index.
- **Impact**:
  - Consolidated search index writes in one asynchronous consumer and established a procedure for atomic index swaps without interrupting search.

### Monorepo CI/CD Optimization and Self-Hosted Git Infrastructure

- **Period**: 2026-07 ~ 2026-12
- **Role**: Automated monorepo CI and set up self-hosted GitLab and Runner infrastructure
- **Tech**: GitLab EE, GitLab Runner, Docker Compose, Colima, Tailscale, AWS S3, IAM, mise, Oxlint, Knip
- **Details**:
  - Generated a CI test matrix for affected projects and separated unit, integration, and E2E runs. Managed tools with `mise` and integrated Oxlint and Knip into CI for static analysis.
  - Hosted GitLab EE with Docker Compose and Colima, restricted access to a private Tailscale network, and configured a shared GitLab Runner on a dedicated VM.
  - Scheduled daily S3 backups with least-privilege IAM permissions and verified backup integrity using SHA-256 checksums and manifests.
  - Automated upgrades with preflight checks and wrote 35 regression test scenarios for backups and upgrades.
- **Impact**:
  - Ran 12,374 tests in 13 minutes 41 seconds on a dedicated Runner VM (4 vCPUs, 10 GiB of memory) without running out of memory.
  - Standardized backup, integrity verification, and upgrade procedures in code.

### Internal Design System and Customer Community Redesign

- **Period**: 2025-07 ~ 2026-12
- **Role**: Built the design system, shared React libraries, and interfaces for the customer site and CMS
- **Tech**: React, Tailwind CSS, Base UI, Storybook, TanStack Query
- **Details**:
  - Created design tokens and shared components including Form, Dialog, Menu, Select, and Listbox. Improved keyboard accessibility and compatibility across Safari, iOS, and Android.
  - Redesigned category search and filters, posts, comments, replies, and mentions in the customer community.
  - Removed the search engine dependency from comment retrieval and synchronized the TanStack Query cache. Built the first CMS screens for member and banner management.
- **Impact**:
  - Rolled out a shared design system with Storybook documentation and browser-based component tests across the customer site, internal CMS, and chat interface.
