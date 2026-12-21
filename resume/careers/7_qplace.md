[Resume](../README.md) > QPLACE · [한국어](./7_qplace_kr.md)

# QPLACE

- 2025-04-22 ~ Present
- Design and build the customer website, internal CMS, backend APIs, internal collaboration tools, and infrastructure for a commercial interior design platform

## Tech Stack

- **Backend & Data**: TypeScript, Hono, PostgreSQL, Kysely, Drizzle ORM, Valkey, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **Frontend & UI**: React 19, TanStack Router, TanStack Query, Tailwind CSS, Base UI, BlockNote, Yjs, Hocuspocus
- **Infra & Testing**: AWS, Docker Compose, GitLab EE, GitLab Runner, Vitest, Playwright, PGlite, Storybook

## Key Projects

### Internal Platform for Real-Time Document Collaboration and Workflow Automation

- **Period**: 2026-10 ~ Present
- **Role**: Full-stack design, development, and deployment automation lead
- **Tech**: TypeScript, Hono, React 19, TanStack Router, BlockNote, Yjs, Hocuspocus, PostgreSQL, Drizzle ORM, pg-boss, Meilisearch, Vitest, Playwright, AWS
- **Details**:
  - Built a TypeScript monorepo (Hono API, standalone worker, React 19 SPA/PWA) with separate CRDT sync and database save states to avoid premature save confirmations
  - Implemented asynchronous indexing and dead-letter queue (DLQ) retries with pg-boss and Meilisearch using a single PostgreSQL transaction for document updates, metadata, and job registration
  - Implemented Google OAuth and JWT authentication with refresh token rotation and reuse detection, RBAC by organization and space, database permission checks at search time, and live connection termination on access revocation
  - Applied shared schemas and idempotency keys to the document automation API and CLI for service accounts
- **Impact**:
  - Delivered a single internal platform for collaborative editing, search, and document automation from initial design through deployment
  - Automated unit tests, end-to-end tests in Chromium and WebKit, and CLI-based deployments and smoke tests with Amazon EC2, Amazon ECR, and AWS Systems Manager (SSM)

### Shared Valkey Read Cache and Explicit Kysely Transactions

- **Period**: 2026-10 ~ 2026-12
- **Role**: Shared backend library design and service API migration
- **Tech**: TypeScript, Kysely, PostgreSQL, Valkey, `xFetch`
- **Details**:
  - Replaced request-wide middleware and the legacy transaction API with explicit Kysely transactions per handler to prevent side effects on failed commits
  - Deferred cookie updates, cache changes, and external notifications until after a successful commit
  - Built a JSON cache for Valkey clusters to reduce read load, with probabilistic early refresh via `xFetch` and atomic writes of values, regeneration costs, and TTLs
  - Implemented cache invalidation on data changes and permission checks on every request, including cache hits
- **Impact**:
  - Prevented side effects from failed commits across authentication, customer, CMS, and media APIs
  - Applied a shared caching policy and regression tests for concurrency and failures to 80 frequently used read paths across the CMS and customer APIs

### Migration to the v2 Platform and Retirement of the Legacy API

- **Period**: 2025-04 ~ 2026-10
- **Role**: Shared web, API, and test framework design, service migration, and legacy API retirement
- **Tech**: TypeScript, Hono, `hono-ssr`, TanStack Router, PostgreSQL, Vitest, PGlite
- **Details**:
  - Built the v2 monorepo to share Hono server-side rendering (`hono-ssr`), authentication, database access, and pagination across services
  - Designed a shared `TestBed` for reusable authenticated client setup and PGlite test database initialization
  - Maintained redirects and a compatibility proxy during migration of the customer website, internal CMS, and domain APIs
  - Migrated identified legacy API consumers to v2 after per-service compatibility checks
- **Impact**:
  - Simplified operations and maintenance through retirement of the legacy API server, dedicated proxy, and deployment configuration
  - Standardized PGlite integration testing across service APIs

### Asynchronous Search Indexing and Zero-Downtime Reindexing Platform

- **Period**: 2026-08 ~ Present
- **Role**: Shared search library, asynchronous consumer, and reindexing CLI design and implementation
- **Tech**: TypeScript, Elasticsearch, PostgreSQL, BullMQ, Valkey
- **Details**:
  - Consolidated search clients and domain queries in a shared library to keep searches consistent across services
  - Removed the PostgreSQL fallback for related content searches
  - Moved indexing jobs from the API to a standalone BullMQ consumer
  - Built a reindexing CLI with index alias initialization, snapshot pinning, and candidate index activation after checks in Valkey
- **Impact**:
  - Consolidated search index writes in a single asynchronous consumer
  - Established a procedure for atomic index swaps without search downtime

### Monorepo CI/CD Optimization and Self-Hosted Git Infrastructure

- **Period**: 2026-07 ~ 2026-12
- **Role**: Monorepo CI automation and self-hosted GitLab and GitLab Runner infrastructure setup
- **Tech**: GitLab EE, GitLab Runner, Docker Compose, Colima, Tailscale, Amazon S3, AWS IAM, mise, Oxlint, Knip
- **Details**:
  - Configured a CI matrix to skip unaffected projects and run unit, integration, and E2E tests separately
  - Integrated tool management with `mise` and static analysis with Oxlint and Knip into CI
  - Deployed GitLab EE via Docker Compose and Colima with private Tailscale access only and a shared GitLab Runner on a dedicated VM
  - Implemented daily S3 backups with least-privilege IAM permissions and integrity checks using SHA-256 checksums and manifests
- **Impact**:
  - Ran 12,374 tests in 13 minutes 41 seconds on a dedicated GitLab Runner VM (4 vCPUs, 10 GiB of memory) without running out of memory
  - Standardized backup, integrity verification, and automated upgrade procedures in code with preflight checks and authored 35 regression test scenarios for backups and upgrades

### Internal Design System and Customer Community Redesign

- **Period**: 2025-07 ~ 2026-12
- **Role**: Design system and shared React library development, plus UI development for the customer website and internal CMS
- **Tech**: React, Tailwind CSS, Base UI, Storybook, TanStack Query
- **Details**:
  - Standardized UI across products with design tokens and shared Form, Dialog, Menu, Select, and Listbox components
  - Redesigned category search and filters, posts, comments, replies, and mentions in the customer community
  - Removed the search engine dependency from comment retrieval and improved TanStack Query cache synchronization
  - Built member and banner management screens for the early internal CMS
- **Impact**:
  - Improved keyboard accessibility and compatibility across Safari, iOS, and Android
  - Applied the shared design system with Storybook documentation and browser-based component tests across the customer website, internal CMS, and chat UI
