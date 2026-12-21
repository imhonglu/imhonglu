[Resume](../README.md) > QPLACE | [한국어](./7_qplace_kr.md)

# QPLACE

- 2025-04-22 ~ Present
- Design and build the customer website, internal CMS, backend APIs, collaboration tools for staff, and infrastructure for a commercial interior design platform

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
  - Tracked CRDT sync and database saves separately in a TypeScript monorepo (Hono API, standalone worker, React 19 SPA/PWA) so edits are not shown as saved before the database commit finishes
  - Queued indexing jobs in the same PostgreSQL transaction that saved documents and metadata, then used pg-boss and Meilisearch for asynchronous indexing and retries from the dead-letter queue (DLQ)
  - Added refresh token rotation and reuse detection to Google OAuth and JWT authentication, enforced RBAC by organization and space, rechecked permissions in the database on each search, and closed live connections when access was revoked
  - Used shared schemas and idempotency keys in the document automation API and CLI for service accounts
- **Impact**:
  - Led the project from initial design through deployment, bringing collaborative editing, search, and document automation into one internal platform
  - Automated unit tests, end-to-end tests in Chromium and WebKit, and CLI-based deployments and smoke tests with Amazon EC2, Amazon ECR, and AWS Systems Manager (SSM)

### Shared Valkey Read Cache and Explicit Kysely Transactions

- **Period**: 2026-10 ~ 2026-12
- **Role**: Shared backend library design and service API migration
- **Tech**: TypeScript, Kysely, PostgreSQL, Valkey, `xFetch`
- **Details**:
  - Replaced request-wide middleware and the legacy transaction API with explicit Kysely transactions in each handler to avoid setting cookies or sending notifications before the commit
  - Deferred cookie updates, cache changes, and external notifications until after a successful commit
  - Built a JSON cache for Valkey clusters to reduce repeated reads, used `xFetch` for early refresh, and stored each value, its regeneration cost, and its TTL in one atomic write
  - Invalidated cache entries when data changed and checked permissions on every request, even on cache hits
- **Impact**:
  - Prevented follow-up actions from running when commits failed in the authentication, customer, CMS, and media APIs
  - Applied a shared caching policy to 80 frequently used read paths in the CMS and customer APIs and added regression tests for concurrency and failure cases

### Migration to the v2 Platform and Retirement of the Legacy API

- **Period**: 2025-04 ~ 2026-10
- **Role**: Shared web, API, and test framework design, service migration, and legacy API retirement
- **Tech**: TypeScript, Hono, `hono-ssr`, TanStack Router, PostgreSQL, Vitest, PGlite
- **Details**:
  - Built shared libraries in the v2 monorepo for Hono server-side rendering (`hono-ssr`), authentication, database access, and pagination
  - Designed a shared `TestBed` so tests could reuse the setup code for authenticated clients and PGlite test databases
  - Maintained redirects and a compatibility proxy while migrating the customer website, internal CMS, and domain APIs
  - Identified services that called the legacy API and checked each one for compatibility before moving it to v2
- **Impact**:
  - Retired the legacy API and removed its server, dedicated proxy, and deployment configuration to reduce the infrastructure we had to run and maintain
  - Standardized PGlite integration testing across service APIs

### Asynchronous Search Indexing and Zero-Downtime Reindexing Platform

- **Period**: 2026-08 ~ Present
- **Role**: Shared search library, asynchronous consumer, and reindexing CLI design and implementation
- **Tech**: TypeScript, Elasticsearch, PostgreSQL, BullMQ, Valkey
- **Details**:
  - Consolidated search clients and domain queries in a shared library to keep searches consistent across services
  - Removed the PostgreSQL fallback for related content searches
  - Moved indexing jobs from the API to a standalone BullMQ consumer
  - Built a reindexing CLI that initializes index aliases, pins snapshots, and checks Valkey to confirm the candidate index is ready before switching to it
- **Impact**:
  - Routed Elasticsearch search index writes through one asynchronous consumer
  - Established a process for swapping indexes atomically without interrupting searches

### Monorepo CI/CD Optimization and Self-Hosted Git Infrastructure

- **Period**: 2026-07 ~ 2026-12
- **Role**: Monorepo CI automation and self-hosted GitLab and GitLab Runner setup
- **Tech**: GitLab EE, GitLab Runner, Docker Compose, Colima, Tailscale, Amazon S3, AWS IAM, mise, Oxlint, Knip
- **Details**:
  - Configured a CI matrix to skip unaffected projects and run unit, integration, and E2E tests separately
  - Used `mise` to manage tools in CI and ran static analysis with Oxlint and Knip
  - Hosted GitLab EE with Docker Compose and Colima, restricted access to the private Tailscale network, and set up a shared GitLab Runner on a dedicated VM
  - Backed up data to S3 daily under a least-privilege IAM policy and verified backup integrity with SHA-256 checksums and manifests
- **Impact**:
  - Ran 12,374 tests in 13 minutes 41 seconds on a dedicated GitLab Runner VM (4 vCPUs, 10 GiB of memory) without running out of memory
  - Codified the steps for backups, integrity checks, and automated upgrades with preflight checks, and wrote 35 regression test scenarios for backups and upgrades

### Internal Design System and Customer Community Redesign

- **Period**: 2025-07 ~ 2026-12
- **Role**: Design system, shared React library, and UI development for the customer website and internal CMS
- **Tech**: React, Tailwind CSS, Base UI, Storybook, TanStack Query
- **Details**:
  - Standardized UI across products with design tokens and shared Form, Dialog, Menu, Select, and Listbox components
  - Redesigned category search and filters, posts, comments, replies, and mentions in the customer community
  - Removed the need for a search engine to fetch comments and improved TanStack Query cache synchronization
  - Built screens for managing members and banners in an early version of the internal CMS
- **Impact**:
  - Improved keyboard accessibility and compatibility across Safari, iOS, and Android
  - Rolled out the design system across the customer website, internal CMS, and chat UI with Storybook documentation and browser-based component tests
