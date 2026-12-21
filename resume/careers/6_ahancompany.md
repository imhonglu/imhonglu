[Resume](../README.md) > Aha&Company · [한국어](./6_ahancompany_kr.md)

# Aha&Company

- 2021-11-15 ~ 2024-08-20 (2 years 9 months)
- Designed backend systems and developed API services and core shared features

## Tech Stack

- TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache

## Key Projects

### Nx Monorepo Adoption and Codebase Improvements

- **Period**: 10 months
- **Role**: Monorepo architecture, shared modules, and API development (team of 4, ≥70%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Unified the codebase in an Nx monorepo with modular services and shared features
  - Designed the ERD and built a mapping layer between the cache and the DBMS
  - Optimized the caching strategy with `xFetch`
  - Built a transpiler to automate API SDK generation and distribution from OpenAPI specifications
  - Introduced E2E tests with third-party service mocks and strengthened type checks for core business logic
- **Impact**:
  - Achieved over 95% E2E test coverage, minimized runtime errors, and improved code safety and developer productivity with stricter type checks
  - Reduced API response times and improved data processing efficiency through cache optimization
  - Streamlined frontend and backend collaboration by automating SDK generation and distribution

### Offerwall Advertising

- **Period**: 2 months
- **Role**: Ad data processing design, API and reward system development (solo, 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed the ERD and built RESTful APIs for ad transactions and rewards
  - Synchronized ad events through a Redis buffer
  - Validated ad transaction data and applied composite indexes
  - Implemented reward confirmation logic based on token price fluctuations
- **Impact**:
  - Reduced API response times, lowered system load, and increased concurrent request throughput with a Redis buffer
  - Improved reward accuracy with token price data

### Expert Homepages and Consultations

- **Period**: 6 months
- **Role**: ERD co-design, API development, and SDK development for third-party consultation APIs (team of 2, API ≥90% · SDK 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed and implemented RESTful APIs for storing and retrieving expert profiles and consultation records
  - Built an internal SDK from OpenAPI specifications with type-safe wrappers to unify request and response models
- **Impact**:
  - Built a management system for expert homepages and consultations
  - Standardized third-party API integration and request models

### Recurring Membership Payments

- **Period**: 4 months
- **Role**: ERD co-design, recurring payment system development, and Redis-based seat allocation and concurrency control (team of 3, recurring payments 100% · seat allocation and concurrency control 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built RESTful APIs for membership and payment management
  - Integrated a payment gateway for recurring card payment registration, cancellation, and failure handling
  - Implemented billing cycle management with automatic renewal date adjustments and regular retries for failed payments
  - Prevented race conditions during concurrent payments with Redis INCR/DECR operations on seat counts
- **Impact**:
  - Automated recurring card payment renewals
  - Prevented overbooking during concurrent checkouts

### In-Service Advertising

- **Period**: 2 months
- **Role**: Ad data model and ERD co-design, ad API development, and third-party ad platform integration (team of 2, ad APIs ≥70% · platform integration 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built APIs for serving and managing ad placements and expert profile ads
  - Collected impression and click data from third-party platforms
- **Impact**:
  - Enabled both ad formats in the service
  - Improved ad performance measurement with impression and click data

### TypeScript Adoption and NestJS Migration

- **Period**: 6 months
- **Role**: ERD design, API development, and data migration scripting (team of 2, APIs ≥70% · migration scripts ≥50%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Defined types from data models and restructured service modules for maintainability and scalability based on analysis of the legacy system
  - Built a strongly typed wrapper for TypeORM Query Builder, optimized queries, and distributed read load with Redis caching
  - Consolidated bulk messaging on an asynchronous queue and developed a shared interface and SDK for interservice messaging
  - Packaged shared modules and set up a private npm registry for code sharing across services
  - Validated operations and monitoring features with an admin dashboard prototype
- **Impact**:
  - Cut API response times to under 100ms and supported 3x as many concurrent users through API restructuring and fewer cache misses
  - Reduced runtime errors by 90% with stricter type checks, cut client errors, and improved build-time error detection rates by enforcing API response types
  - Improved message processing performance and service throughput with asynchronous bulk delivery
