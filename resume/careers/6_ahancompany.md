[Resume](../README.md) > Aha&Company · [한국어](./6_ahancompany_kr.md)

# Aha&Company

- 2021-11-15 ~ 2024-08-20 (2 years 9 months)
- Designed backend systems and developed API services and shared features.

## Tech Stack

- TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, Nx, OpenAPI, AWS ECS, AWS RDS, AWS ElastiCache

## Key Projects

### Nx Monorepo Adoption and Codebase Improvements

- **Period**: 10 months
- **Role**: Designed the Monorepo architecture and developed shared modules and APIs (team of 4, ≥70% contribution)
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, Nx, OpenAPI, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**:
  - Unified the codebase with Nx, modularized services, implemented shared features, and designed the ERD
  - Optimized caching with `xFetch` and built a mapping layer between the cache and DBMS
  - Built a transpiler to automate API SDK generation and distribution from OpenAPI specifications
  - Introduced E2E tests with third-party service mocks and strengthened type checks for core business logic
- **Impact**:
  - Achieved over 95% E2E test coverage and minimized runtime errors
  - Reduced API response times and improved data processing efficiency through caching
  - Streamlined frontend and backend collaboration with automated SDK delivery and improved code safety and productivity with stricter types

### Offerwall Advertising

- **Period**: 2 months
- **Role**: Designed ad data processing and built the APIs and reward system (1 developer, 100% contribution)
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**:
  - Designed the ERD and built RESTful APIs for ad transactions and rewards
  - Synchronized ad events through a Redis buffer, applied composite indexes, and validated transaction data
  - Integrated token prices into reward confirmation logic
- **Impact**:
  - Reduced API response times and system load while handling more concurrent requests
  - Improved reward accuracy by accounting for token price fluctuations

### Expert Homepages and Consultations

- **Period**: 6 months
- **Role**: Co-designed the ERD, built APIs (≥90%), and developed the third-party consultation SDK (100%) on a team of 2
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**:
  - Designed and built RESTful APIs to store and retrieve expert profiles and consultation records
  - Built an internal SDK from OpenAPI specifications and unified request and response models with type-safe wrappers
- **Impact**: Enabled expert homepage and consultation management and standardized third-party API integration and request models

### Recurring Membership Payments

- **Period**: 4 months
- **Role**: Co-designed the ERD, built the recurring payment system (100%), and implemented Redis seat allocation and concurrency control (100%) on a team of 3
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**:
  - Built RESTful APIs for memberships and payments and integrated a payment gateway to handle card subscriptions, cancellations, and failures
  - Implemented billing cycles, scheduled retries for failed payments, and automated renewal date adjustments
  - Used Redis INCR/DECR to prevent race conditions when allocating seats during concurrent payments
- **Impact**: Automated card payment renewals and prevented overbooking during concurrent checkouts

### In-Service Advertising

- **Period**: 2 months
- **Role**: Co-designed the ad data model and ERD, developed ad APIs (≥70%), and integrated third-party ad platforms (100%) on a team of 2
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**: Built APIs to serve and manage ad placements and expert profile ads and collected impressions and clicks from third-party platforms
- **Impact**: Enabled both ad formats in the service and improved performance measurement with impression and click data

### TypeScript Adoption and NestJS Migration

- **Period**: 6 months
- **Role**: Designed the ERD, developed APIs (≥70%), and wrote data migration scripts (≥50%) on a team of 2
- **Tech**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **Details**:
  - Analyzed the legacy system, derived types from data models, and restructured service modules for maintainability and scalability
  - Built a strongly typed TypeORM Query Builder wrapper, optimized queries, and distributed read load with Redis caching
  - Consolidated bulk messaging on an asynchronous queue and built a shared interface and SDK for interservice messaging
  - Packaged shared modules in a private npm registry for reuse across services
  - Prototyped an admin dashboard to validate operations and monitoring features
- **Impact**:
  - Cut API response times to under 100ms and supported 3x as many concurrent users by restructuring APIs and reducing cache misses
  - Reduced runtime errors by 90% with stricter types and caught more errors at build time by enforcing API response types, reducing client errors
  - Improved message processing performance and service throughput with asynchronous bulk delivery
