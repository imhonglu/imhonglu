[English](./README.md) | [한국어](./README_KR.md)

# 정범구 Jung Beom-Ku

## 요약

2016년부터 웹 애플리케이션과 백엔드 시스템을 개발해 온 풀스택 및 플랫폼 엔지니어입니다.
프론트엔드 팀을 이끈 뒤 월간 활성 사용자(MAU)가 1천만 명 이상인 [아하(Aha)](https://www.a-ha.io/)의 백엔드 아키텍처를 설계했습니다.
현재 [큐플레이스(QPLACE)](https://www.qplace.kr/)에서 제품 개발과 플랫폼 엔지니어링을 담당합니다.
레거시 시스템 단순화, TypeScript 타입 안전성 강화, 테스트 및 배포 자동화에 집중합니다.

## 주요 성과

- 큐플레이스(QPLACE) 차세대 플랫폼(v2) 전환과 PGlite 통합 테스트 표준화, 레거시 API 서버와 전용 프록시 폐기로 운영 구조 단순화
- 큐플레이스(QPLACE) API를 Kysely 명시적 트랜잭션으로 전환해 커밋 실패 시 외부 부수 효과를 차단하고, CMS와 고객 API 반복 조회 **80곳**에 Valkey `xFetch` 공통 캐시를 적용했으며, 독립 GitLab Runner VM에서 **테스트 12,374건**을 **13분 41초**에 실행
- 아하(Aha) 백엔드를 TypeScript와 NestJS로 마이그레이션해 런타임 오류를 **90% 이상** 줄이고, Redis 캐싱과 쿼리 최적화로 API 응답 시간을 **100ms 이내**로 단축하고 동시 접속자 **3배 이상** 지원했으며, 서드파티 모킹으로 **E2E 테스트 커버리지 95% 이상** 달성
- 소프트웨어인라이프와 주피타카 프론트엔드 팀 리드로서 Lerna 모노레포와 Storybook 디자인 시스템으로 개발 속도를 **30%** 높이고, 소프트웨어인라이프에서 React Teams Add-on LCP를 **5초 이상에서 200ms 이하**로 단축

## 핵심 기술

- **언어 및 런타임**: TypeScript, JavaScript, Python, Bash
- **백엔드 및 데이터**: Hono, NestJS, Kysely, Drizzle ORM, TypeORM, PostgreSQL, Valkey, Redis, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **프론트엔드 및 UI**: React, React Native, TanStack Router, TanStack Query, Tailwind CSS, Base UI, Storybook, Yjs, Hocuspocus
- **인프라, 테스트 및 CI/CD**: AWS, Docker Compose, GitLab Runner, Vitest, Playwright, PGlite, Nx

## 경력 사항

| 회사명 | 직무 | 근무 기간 | 재직 기간 | 핵심 영역 | 상세 |
| --- | --- | --- | --- | --- | --- |
| 큐플레이스 | Full-Stack Engineer | 2025-04-22 ~ 현재 | 재직 중 | 차세대 플랫폼(v2) 전환, 실시간 협업 플랫폼, 검색 및 캐시, CI 인프라 | [상세](./careers/7_qplace_kr.md) |
| 아하앤컴퍼니 | Backend Engineer | 2021-11-15 ~ 2024-08-20 | 2년 9개월 | MAU 1천만+ API, NestJS 마이그레이션, Nx 모노레포, E2E 테스트 | [상세](./careers/6_ahancompany_kr.md) |
| 소프트웨어인라이프 | Frontend Lead | 2021-04-26 ~ 2021-11-12 | 6개월 | 차세대 ERP 프론트엔드 리드, 디자인 시스템, LCP 최적화 | [상세](./careers/5_softwareinlife_kr.md) |
| 주피타카 | Frontend Lead | 2020-07-01 ~ 2021-04-05 | 9개월 | 차세대 앱 아키텍처, Lerna 모노레포, 디자인 시스템 | [상세](./careers/4_jupitaka_kr.md) |
| 브레인크루 | Full-Stack Engineer | 2018-12-10 ~ 2020-07-01 | 1년 6개월 | 교육 및 뉴스레터 서비스 2종 출시, AWS CI/CD | [상세](./careers/3_braincrew_kr.md) |
| 세이브택스 | Full-Stack Engineer | 2017-08-07 ~ 2018-11-23 | 1년 3개월 | 세무대리 앱 POC, 회사 홈페이지, ADB 자동화 도구 | [상세](./careers/2_savetax_kr.md) |
| 뉴스젤리 | Solution Engineer | 2016-09-08 ~ 2017-08-01 | 10개월 | 데이터 시각화 솔루션 구축, CLI 기반 Linux 배포 자동화 | [상세](./careers/1_newsjelly_kr.md) |

## 공개 프로젝트

- [@imhonglu/new-wheels](https://github.com/imhonglu/new-wheels): JSON Schema Draft 2020-12 기반 런타임 검증과 타입 추론을 지원하는 [@imhonglu/json-schema](https://github.com/imhonglu/new-wheels/blob/main/libs/json-schema/README_KR.md)를 포함한 TypeScript 라이브러리 모노레포
- [agent-skills](https://github.com/imhonglu/agent-skills): `npx skills`로 설치해 재사용 가능한 코딩 에이전트용 스킬 모음
- [sticky-memo](https://github.com/imhonglu/sticky-memo): Rust와 GPUI로 만든 다중 창 지원 Windows 네이티브 메모 앱

## 학력 및 기타

- 육군 체계운용담당관 (2011 ~ 2015)
- 군자공업고등학교 전자과 (2007 ~ 2010)
