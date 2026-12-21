[Resume](../README.md) > Aha&Company · [한국어](./6_ahancompany_kr.md)

# Aha&Company

- 2021-11-15 ~ 2024-08-20 (2 years 9 months)
- Designed backend systems and developed API services and core shared features

## Tech Stack

- TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache

## Key Projects

### Nx Monorepo Adoption and Codebase Improvements

- **Period**: 10 months
- **Role**: Nx monorepo architecture design and implementation, shared module and API development (4 engineers, API development ≥70%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed and implemented an Nx monorepo to unify the codebase, modularize services, and share common functionality
  - Designed the ERD and built a mapping layer between the cache and the DBMS
  - Optimized the caching strategy with `xFetch`
  - Built a transpiler to automate API SDK generation and distribution from OpenAPI specifications
  - Introduced E2E tests with third-party service mocks and strengthened the type system for core business logic
- **Impact**:
  - Achieved at least 95% E2E test coverage and minimized runtime errors
  - Improved code safety and developer productivity by strengthening the type system
  - Reduced API response times and improved data processing efficiency through cache optimization
  - Streamlined frontend and backend collaboration by automating SDK generation and distribution

### Offerwall Advertising

- **Period**: 2 months
- **Role**: Ad data processing design, API and reward system development (solo, 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed the ERD and built RESTful APIs for ad transactions and rewards
  - Synchronized advertising event and transaction data through a Redis buffer
  - Validated ad transaction data and applied composite indexes
  - Implemented reward confirmation logic based on token price fluctuations
- **Impact**:
  - Reduced API response times, lowered system load, and increased concurrent request throughput with a Redis buffer
  - Improved reward accuracy with token price data

### Expert Homepages and Consultations

- **Period**: 6 months
- **Role**: ERD co-design, API development, and SDK development for third-party consultation APIs (2 engineers, API ≥90% · SDK 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Designed and implemented RESTful APIs for storing and retrieving expert profiles and consultation records
  - Built an internal SDK from OpenAPI specifications with type-safe wrappers to unify request and response models
- **Impact**:
  - Built a management system for expert homepages and consultations
  - Standardized third-party API integration and request models

### Subscription Membership System

- **Period**: 4 months
- **Role**: ERD co-design, recurring billing system development, and Redis-based seat allocation and concurrency control (3 engineers, recurring billing 100% · seat allocation & concurrency 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built RESTful APIs for membership and payment management
  - Integrated a payment gateway for recurring card payment registration, cancellation, and failure handling
  - Implemented billing cycle management with automatic renewal date adjustments and regular retries for failed payments
  - Prevented race conditions during concurrent payments with Redis INCR/DECR operations on seat counts
- **Impact**:
  - Automated recurring card payment renewals
  - Stabilized concurrent payment processing and prevented overbooking with Redis

### In-Service Advertising

- **Period**: 2 months
- **Role**: Ad data model and ERD co-design, ad API development, and third-party ad platform integration (2 engineers, API ≥70% · platform integration 100%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Built APIs for serving and managing ad placements and expert profile ads
  - Collected impression and click data from third-party platforms
- **Impact**:
  - Enabled both ad formats in the service
  - Enabled analysis and use of ad performance data by collecting impression and click metrics

### TypeScript Adoption and NestJS Migration

- **Period**: 6 months
- **Role**: ERD design, API development, data transfer, and migration script development (2 engineers, API ≥70% · data transfer & migration scripts ≥50%)
- **Tech**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **Details**:
  - Defined types from data models and restructured service modules for maintainability and scalability based on analysis of the legacy system
  - Built a strongly typed wrapper for TypeORM Query Builder, optimized queries, and distributed read load with Redis caching
  - Consolidated bulk messaging on an asynchronous queue and developed a shared interface and SDK for interservice messaging
  - Packaged shared modules and set up a private npm registry for code sharing across services
  - Validated operations and monitoring features with an admin dashboard prototype
- **Impact**:
  - Cut API response times to 100ms or less and supported at least 3x as many concurrent users by optimizing Redis caching and queries, reducing cache misses, and restructuring APIs
  - Reduced runtime errors by at least 90% with a stronger type system and enforced API response types, reducing client errors and improving build-time error detection rates
  - Improved message processing performance and service throughput with asynchronous bulk delivery
