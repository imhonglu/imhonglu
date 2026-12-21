[Resume](../README.md) > Aha&Company · [한국어](./6_ahancompany_kr.md)

# Aha&Company

- 2021-11-15 ~ 2024-08-20 (2 years 9 months)
- Designed backend systems and developed API services and core shared features

## Tech Stack

- TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache

## Key Projects

### Nx Monorepo Adoption and Codebase Improvements

- **Period**: 10 months
- **Role**: Nx monorepo design and implementation, shared module and API development (team of 4)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Unified the codebase in an Nx monorepo and split services into modules to share common functionality
  - Designed the ERD and built a mapping layer between the cache and the DBMS
  - Optimized the caching strategy with `xFetch`
  - Built a transpiler to automate API SDK generation and distribution from OpenAPI specifications
  - Introduced E2E tests with third-party service mocks and strengthened the type system for core business logic
- **Impact**:
  - Achieved at least 95% E2E test coverage and minimized runtime errors
  - Improved code safety and developer productivity with stronger typing
  - Reduced API response times and improved data processing efficiency through cache optimization
  - Streamlined frontend and backend collaboration by automating SDK generation and distribution

### Offerwall Advertising

- **Period**: 2 months
- **Role**: Ad data processing design, API and reward system development (solo)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed the ERD and built RESTful APIs for ad transactions and rewards
  - Used a Redis buffer to synchronize ad event and transaction data
  - Validated ad transaction data and applied composite indexes
  - Factored token price changes into reward confirmation
- **Impact**:
  - Reduced API latency and system load while increasing concurrent request throughput with Redis buffering
  - Improved reward accuracy with token price data

### Expert Homepages and Consultations

- **Period**: 6 months
- **Role**: ERD co-design, API development, and SDK development for third-party consultation APIs (team of 2)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed and built RESTful APIs to store and retrieve expert profiles and consultation records
  - Unified request and response models with type-safe wrappers in an internal SDK built from OpenAPI specifications
- **Impact**:
  - Built a management system for expert homepages and consultations
  - Standardized third-party API integration and request models

### Subscription Membership System

- **Period**: 4 months
- **Role**: ERD co-design, recurring billing system development, and Redis-based seat allocation and concurrency control (team of 3)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built RESTful APIs for membership and payment management
  - Integrated a payment gateway for recurring card payment registration, cancellation, and failure handling
  - Automated renewal date adjustments and scheduled retries for failed payments in each billing cycle
  - Used Redis INCR/DECR to update seat counts and prevent race conditions during concurrent payments
- **Impact**:
  - Automated recurring card payment renewals
  - Stabilized concurrent payment processing and prevented overbooking with Redis

### In-Service Advertising

- **Period**: 2 months
- **Role**: Ad data model and ERD co-design, ad API development, and third-party ad platform integration (team of 2)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built APIs for serving and managing ad placements and expert profile ads
  - Collected impression and click data from third-party platforms
- **Impact**:
  - Supported both ad formats in the service
  - Made impression and click metrics available for ad performance analysis

### TypeScript Adoption and NestJS Migration

- **Period**: 6 months
- **Role**: ERD design, API development, migration script development, and data migration (team of 2)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Analyzed the legacy system, defined types for each data model, and restructured modules for maintainability and scalability
  - Built a strongly typed wrapper for TypeORM Query Builder, optimized queries, and distributed read load with Redis caching
  - Consolidated bulk messaging on an asynchronous queue and developed a shared interface and SDK for interservice messaging
  - Packaged shared modules and set up a private npm registry for code sharing across services
  - Validated operations and monitoring features with an admin dashboard prototype
- **Impact**:
  - Cut API response times to 100ms or less and supported at least 3x as many concurrent users by tuning Redis caching and queries, reducing cache misses, and restructuring APIs
  - Strengthened typing and enforced API response types, cutting runtime errors by at least 90%, reducing client errors, and improving build-time error detection
  - Improved message processing performance and service throughput with asynchronous bulk delivery
