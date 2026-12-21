[이력서](../README_KR.md) > 큐플레이스 · [English](./7_qplace.md)

# 큐플레이스

- 2025-04-22 ~ 현재
- 상업공간 인테리어 플랫폼의 고객 웹·운영 CMS·백엔드 API와 사내 협업·인프라 기반을 설계·개발하고 있습니다.

## 주요 기술 스택

- **백엔드·데이터**: TypeScript, Hono, PostgreSQL, Kysely, Drizzle ORM, Valkey, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **프론트엔드·UI**: React 19, TanStack Router, TanStack Query, Tailwind CSS, Base UI, BlockNote, Yjs, Hocuspocus
- **인프라·테스트**: AWS, Docker Compose, GitLab EE, GitLab Runner, Vitest, Playwright, PGlite, Storybook

## 주요 프로젝트

### 실시간 문서 협업 및 사내 업무 플랫폼 구축

- **기간**: 2026-10 ~ 현재
- **역할**: 풀스택 설계·개발 및 배포 자동화 주도
- **기술**: TypeScript, Hono, React 19, BlockNote, Yjs, Hocuspocus, PostgreSQL, pg-boss, Meilisearch, AWS
- **내용**:
  - TypeScript 모노레포에 Hono API, 독립 워커, React 19 SPA/PWA를 구성하고 CRDT 기반 공동 편집에서 동기화 상태와 DB 저장 완료 상태를 구분했습니다.
  - 문서·메타데이터 저장과 색인 작업 등록을 하나의 PostgreSQL 트랜잭션으로 묶었습니다. pg-boss와 Meilisearch로 비동기 색인과 실패 작업(DLQ) 재처리를 구현하고 검색 시 DB에서 권한을 재검증했습니다.
  - Google OAuth와 JWT 인증에 리프레시 토큰 회전·재사용 탐지를 적용했습니다. 조직·공간별 역할 기반 접근 제어(RBAC)를 구현하고 권한 회수 시 실시간 연결을 무효화했습니다.
  - 서비스 계정용 문서 자동화 API와 CLI에 공통 스키마와 멱등성 키를 적용하고 EC2·ECR·SSM 기반 배포와 스모크 테스트를 CLI로 자동화했습니다.
- **성과**:
  - 초기 설계부터 배포까지 맡아 문서 공동 편집·검색·자동화를 하나의 사내 업무 플랫폼으로 제공했습니다.
  - 단위 테스트와 Chromium·WebKit에서 실행하는 E2E 테스트를 자동화했습니다.

### Valkey 공통 조회 캐시 구축 및 Kysely 트랜잭션 구조 개편

- **기간**: 2026-10 ~ 2026-12
- **역할**: 백엔드 공통 라이브러리 설계 및 서비스 API 전환
- **기술**: TypeScript, Kysely, PostgreSQL, Valkey, `xFetch`
- **내용**:
  - 요청 단위 트랜잭션 미들웨어를 핸들러별 명시적 Kysely 트랜잭션으로 교체하고 기존 트랜잭션 API를 제거했습니다. 쿠키 설정·캐시 변경·외부 알림은 커밋 성공 후에만 실행하도록 분리했습니다.
  - Valkey 클러스터에서 동작하는 JSON 캐시와 `xFetch` 기반 확률적 조기 갱신 미들웨어를 구현했습니다. 캐시 값과 재생성 비용, TTL을 원자적으로 저장했습니다.
  - 데이터 변경 시 캐시를 무효화하고 캐시 적중 여부와 관계없이 요청마다 권한을 확인했습니다.
- **성과**:
  - 인증·고객·CMS·미디어 API에서 커밋에 실패한 변경 사항이 외부에 반영되는 문제를 방지했습니다.
  - CMS·고객 API의 반복 조회 지점 80곳에 공통 캐시 정책과 동시성·장애 회귀 테스트를 적용했습니다.

### 차세대 플랫폼(v2) 전환 및 레거시 API 퇴역

- **기간**: 2025-04 ~ 2026-10
- **역할**: 공통 웹·API·테스트 프레임워크 설계, 서비스 이관 및 레거시 정리
- **기술**: TypeScript, Hono, `hono-ssr`, PostgreSQL, PGlite
- **내용**:
  - v2 모노레포를 설계하고 Hono 기반 서버 렌더링 라이브러리(`hono-ssr`)와 인증·DB·페이지네이션 공통 라이브러리를 구축했습니다.
  - 인증 클라이언트 설정과 PGlite 테스트 DB 초기화 코드를 재사용할 수 있도록 공통 `TestBed`를 설계했습니다.
  - 고객 웹·운영 CMS·도메인 API를 이관하는 동안 리다이렉트와 호환 프록시를 운영했습니다. 기존 API를 호출하는 서비스별로 호환성을 검증하고 v2로 전환했습니다.
- **성과**:
  - 레거시 API 서버와 전용 프록시·배포 설정을 폐기해 운영·유지보수 대상을 줄였습니다.
  - 서비스 API 전반에서 PGlite 기반 통합 테스트 방식을 표준화했습니다.

### 비동기 검색 색인 및 무중단 재색인 플랫폼 구축

- **기간**: 2026-08 ~ 현재
- **역할**: 공통 검색 라이브러리, 비동기 컨슈머 및 재색인 CLI 설계·구현
- **기술**: TypeScript, Elasticsearch, PostgreSQL, BullMQ, Valkey
- **내용**:
  - 서비스별로 흩어진 검색 클라이언트와 도메인 조회 로직을 공통 라이브러리로 통합하고 관련 콘텐츠 검색의 PostgreSQL 대체 조회 경로를 제거했습니다.
  - API에서 색인 작업을 분리해 독립된 BullMQ 컨슈머가 처리하도록 변경했습니다.
  - 재색인 CLI에서 인덱스 별칭을 초기화하고 스냅샷을 고정했습니다. Valkey로 활성화 조건을 확인한 뒤 후보 인덱스로 전환하도록 구현했습니다.
- **성과**:
  - 검색 색인 쓰기를 단일 비동기 컨슈머로 통합하고 검색 서비스 중단 없이 인덱스를 원자적으로 전환하는 절차를 확립했습니다.

### 모노레포 CI/CD 최적화 및 자체 호스팅 Git 인프라 구축

- **기간**: 2026-07 ~ 2026-12
- **역할**: 모노레포 CI 자동화 및 자체 호스팅 GitLab·Runner 인프라 구축
- **기술**: GitLab EE, GitLab Runner, Docker Compose, Colima, Tailscale, AWS S3, IAM, mise, Oxlint, Knip
- **내용**:
  - 변경 영향을 받는 프로젝트만 테스트하도록 CI 실행 매트릭스를 구성하고 단위·통합·E2E 테스트를 분리했습니다. `mise`로 도구 환경을 관리하고 Oxlint·Knip 정적 분석을 CI에 통합했습니다.
  - Docker Compose와 Colima로 GitLab EE를 자체 호스팅하고 Tailscale 사설망으로 접근을 제한했습니다. 공용 GitLab Runner는 별도 VM에 구성했습니다.
  - 최소 권한 IAM 정책으로 S3 일일 백업을 구성하고 SHA-256 체크섬과 매니페스트로 백업 무결성을 검증했습니다.
  - 사전 검사를 거쳐 업그레이드하도록 자동화하고 백업·업그레이드 절차를 검증하는 회귀 테스트 시나리오 35개를 작성했습니다.
- **성과**:
  - 독립 Runner VM(4 vCPU·10 GiB)에서 테스트 12,374개를 메모리 부족(OOM) 없이 13분 41초에 실행했습니다.
  - 백업·무결성 검증·업그레이드 절차를 코드로 표준화했습니다.

### 사내 디자인 시스템 구축 및 고객 웹 커뮤니티 개편

- **기간**: 2025-07 ~ 2026-12
- **역할**: 디자인 시스템·공통 React 라이브러리 구축 및 고객 웹·CMS UI 개발
- **기술**: React, Tailwind CSS, Base UI, Storybook, TanStack Query
- **내용**:
  - 디자인 토큰과 Form·Dialog·Menu·Select·Listbox 등 공통 컴포넌트를 구축하고 키보드 접근성과 Safari·iOS·Android 환경의 호환성을 개선했습니다.
  - 고객 웹 커뮤니티의 카테고리 검색·필터, 게시글, 댓글·대댓글, 멘션 기능을 개편했습니다.
  - 댓글 조회에서 검색엔진 의존성을 제거하고 TanStack Query 캐시를 동기화했습니다. 초기 운영 CMS의 회원·배너 관리 화면도 구현했습니다.
- **성과**:
  - Storybook 문서와 브라우저 컴포넌트 테스트를 갖춘 디자인 시스템을 고객 웹·운영 CMS·채팅 UI에 공통 적용했습니다.
