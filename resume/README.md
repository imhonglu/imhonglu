[English](./README.md) · [한국어](./README_KR.md)

# Jung Beom-Ku

## Summary

I'm a full-stack and platform engineer with experience building web applications and backend systems since 2016.
I led frontend teams and later designed backend architecture for [Aha](https://www.a-ha.io/), a platform with at least 10 million monthly active users.
I now work on product development and platform engineering at [QPLACE](https://www.qplace.kr/).
I focus on simplifying legacy systems, strengthening type safety with TypeScript, and automating testing and deployment.

## Selected Highlights

- Migrated QPLACE services to the v2 platform, standardized integration testing with PGlite, and simplified operations by retiring the legacy API server and its dedicated proxy
- Prevented external side effects on failed commits with explicit Kysely transactions at QPLACE, applied a shared Valkey `xFetch` cache to **80** frequently used read paths across the CMS and customer APIs, and ran **12,374 tests in 13 minutes 41 seconds** on a dedicated GitLab Runner VM
- Reduced runtime errors **by at least 90%** by migrating Aha's backend to TypeScript and NestJS, used Redis caching and query optimization to cut API response times to **100ms or less** and support **at least 3x** as many concurrent users, and achieved **at least 95% E2E test coverage** by mocking third-party services
- Led frontend teams at SoftwareInLife and Jupitaka, improved development speed by **30%** with Lerna monorepos and Storybook design systems, and cut LCP for a React Teams Add-on at SoftwareInLife from **at least 5 seconds to 200ms or less**

## Core Skills

- **Languages & Runtimes**: TypeScript, JavaScript, Python, Bash
- **Backend & Data**: Hono, NestJS, Kysely, Drizzle ORM, TypeORM, PostgreSQL, Valkey, Redis, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **Frontend & UI**: React, React Native, TanStack Router, TanStack Query, Tailwind CSS, Base UI, Storybook, Yjs, Hocuspocus
- **Infrastructure, Testing & CI/CD**: AWS, Docker Compose, GitLab Runner, Vitest, Playwright, PGlite, Nx

## Work Experience

| Company | Position | Employment Period | Duration | Focus | Details |
| --- | --- | --- | --- | --- | --- |
| QPLACE | Full-Stack Engineer | 2025-04-22 ~ Present | Current | v2 migration · Real-time collaboration platform · Search and caching · CI infrastructure | [Details](./careers/7_qplace.md) |
| Aha&Company | Backend Engineer | 2021-11-15 ~ 2024-08-20 | 2 years 9 months | APIs for 10M+ MAU · NestJS migration · Nx monorepo · E2E testing | [Details](./careers/6_ahancompany.md) |
| SoftwareInLife | Frontend Lead | 2021-04-26 ~ 2021-11-12 | 6 months | Frontend leadership for a next-generation ERP · Design system · LCP optimization | [Details](./careers/5_softwareinlife.md) |
| Jupitaka | Frontend Lead | 2020-07-01 ~ 2021-04-05 | 9 months | Next-generation app architecture · Lerna monorepo · Design system | [Details](./careers/4_jupitaka.md) |
| BrainCrew | Full-Stack Engineer | 2018-12-10 ~ 2020-07-01 | 1 year 6 months | Education and newsletter platform launches · AWS CI/CD | [Details](./careers/3_braincrew.md) |
| SaveTax | Full-Stack Engineer | 2017-08-07 ~ 2018-11-23 | 1 year 3 months | Tax advisory app proof of concept · Company website · ADB automation tools | [Details](./careers/2_savetax.md) |
| NewsJelly | Solution Engineer | 2016-09-08 ~ 2017-08-01 | 10 months | Data visualization deployments · Linux deployment automation via CLI | [Details](./careers/1_newsjelly.md) |

## Public Projects

- [@imhonglu/new-wheels](https://github.com/imhonglu/new-wheels) — TypeScript library monorepo featuring [@imhonglu/json-schema](https://github.com/imhonglu/new-wheels/blob/main/libs/json-schema/README.md), a JSON Schema Draft 2020-12 implementation with runtime validation and type inference
- [agent-skills](https://github.com/imhonglu/agent-skills) — Reusable coding agent skills distributed via `npx skills`
- [sticky-memo](https://github.com/imhonglu/sticky-memo) — Native Windows sticky notes app with multi-window support, built with Rust and GPUI

## Background

- ROK Army System Operation Officer (2011 ~ 2015)
- Gunja Technical High School, Department of Electronics (2007 ~ 2010)
