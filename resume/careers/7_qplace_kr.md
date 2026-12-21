[이력서](../README_KR.md) > 큐플레이스 | [English](./7_qplace.md)

# 큐플레이스

- 2025-04-22 ~ 현재
- 상업 공간 인테리어 플랫폼의 고객 웹사이트, 운영 CMS, 백엔드 API와 사내 협업 도구, 인프라 설계와 개발

## 주요 기술 스택

- **백엔드 및 데이터**: TypeScript, Hono, PostgreSQL, Kysely, Drizzle ORM, Valkey, Elasticsearch, Meilisearch, BullMQ, pg-boss
- **프론트엔드 및 UI**: React 19, TanStack Router, TanStack Query, Tailwind CSS, Base UI, BlockNote, Yjs, Hocuspocus
- **인프라 및 테스트**: AWS, Docker Compose, GitLab EE, GitLab Runner, Vitest, Playwright, PGlite, Storybook

## 주요 프로젝트

### 실시간 문서 협업 및 사내 업무 자동화 플랫폼 구축

- **기간**: 2026-10 ~ 현재
- **역할**: 풀스택 설계, 개발 및 배포 자동화 주도
- **기술**: TypeScript, Hono, React 19, TanStack Router, BlockNote, Yjs, Hocuspocus, PostgreSQL, Drizzle ORM, pg-boss, Meilisearch, Vitest, Playwright, AWS
- **내용**:
  - TypeScript 모노레포(Hono API, 독립 워커, React 19 SPA/PWA)에서 실제 저장 전에 완료로 표시되지 않도록 CRDT 동기화 상태와 DB 저장 상태 분리
  - 문서와 메타데이터 저장, 색인 작업 등록을 하나의 PostgreSQL 트랜잭션으로 묶고 pg-boss와 Meilisearch로 비동기 색인과 실패 작업 큐(DLQ) 재처리 구현
  - Google OAuth와 JWT 인증에 리프레시 토큰 회전과 재사용 탐지를 적용하고, 조직과 공간별 역할 기반 접근 제어(RBAC), 검색 시 DB 권한 재확인, 권한 회수 시 실시간 연결 종료 구현
  - 서비스 계정용 문서 자동화 API 및 CLI에 공통 스키마와 멱등성 키 적용
- **성과**:
  - 문서 공동 편집, 검색, 자동화를 한곳에 모은 사내 업무 플랫폼의 초기 설계부터 배포까지 주도
  - 단위 테스트, Chromium과 WebKit E2E 테스트, Amazon EC2, Amazon ECR, AWS Systems Manager(SSM)를 활용한 CLI 기반 배포 및 스모크 테스트 자동화

### Valkey 공통 조회 캐시 구축 및 Kysely 명시적 트랜잭션 전환

- **기간**: 2026-10 ~ 2026-12
- **역할**: 백엔드 공통 라이브러리 설계 및 서비스 API 전환
- **기술**: TypeScript, Kysely, PostgreSQL, Valkey, `xFetch`
- **내용**:
  - 커밋이 실패했을 때 쿠키나 알림이 먼저 반영되지 않도록 요청 단위 미들웨어와 기존 트랜잭션 API를 핸들러별 Kysely 명시적 트랜잭션으로 교체
  - 쿠키 설정, 캐시 변경, 외부 알림을 커밋 성공 후에만 실행하도록 분리
  - 반복 조회 부하를 줄이기 위해 Valkey 클러스터용 JSON 캐시를 만들고 `xFetch` 조기 갱신과 값, 재생성 비용, TTL의 원자적 저장 구현
  - 데이터가 바뀌면 캐시를 무효화하고 캐시 적중 여부와 관계없이 요청마다 권한 확인
- **성과**:
  - 인증, 고객, CMS, 미디어 API에서 커밋 실패 시 후속 처리가 잘못 실행되는 문제 방지
  - CMS와 고객 API의 반복 조회 지점 80곳에 공통 캐시 정책을 적용하고 동시성 문제와 장애에 대비한 회귀 테스트 추가

### 차세대 플랫폼(v2) 전환 및 레거시 API 폐기

- **기간**: 2025-04 ~ 2026-10
- **역할**: 공통 웹, API, 테스트 프레임워크 설계, 서비스 이관 및 레거시 API 폐기
- **기술**: TypeScript, Hono, `hono-ssr`, TanStack Router, PostgreSQL, Vitest, PGlite
- **내용**:
  - 여러 서비스가 함께 쓸 v2 모노레포에 Hono 서버 렌더링(`hono-ssr`), 인증, DB 접근, 페이지네이션 공통 라이브러리 구축
  - 인증 클라이언트 설정과 PGlite 테스트 DB 초기화 코드를 재사용할 수 있도록 공통 `TestBed` 설계
  - 고객 웹사이트, 운영 CMS, 도메인 API 이관 중 리다이렉트와 호환 프록시 운영
  - 기존 API를 호출하는 서비스를 찾아 각각 호환성을 확인한 뒤 v2로 전환
- **성과**:
  - 레거시 API를 폐기하면서 서버, 전용 프록시, 배포 설정을 제거해 운영과 유지보수 범위 축소
  - 서비스 API 전반의 PGlite 기반 통합 테스트 방식 표준화

### 비동기 검색 색인 및 무중단 재색인 플랫폼 구축

- **기간**: 2026-08 ~ 현재
- **역할**: 공통 검색 라이브러리, 비동기 컨슈머, 재색인 CLI 설계와 구현
- **기술**: TypeScript, Elasticsearch, PostgreSQL, BullMQ, Valkey
- **내용**:
  - 서비스 간 검색 일관성을 위해 검색 클라이언트와 도메인 조회 로직을 공통 라이브러리로 통합
  - 관련 콘텐츠 검색에서 PostgreSQL로 대체 조회하던 경로 제거
  - API에서 색인 작업을 분리해 독립 BullMQ 컨슈머로 이관
  - 재색인 CLI에 인덱스 별칭 초기화와 스냅샷 고정 기능을 추가하고, Valkey에서 전환 조건을 확인한 뒤 후보 인덱스를 활성화하도록 구현
- **성과**:
  - Elasticsearch 검색 색인 쓰기를 단일 비동기 컨슈머로 통합
  - 검색 서비스 중단 없이 인덱스를 원자적으로 전환하는 절차 확립

### 모노레포 CI/CD 최적화 및 자체 호스팅 Git 인프라 구축

- **기간**: 2026-07 ~ 2026-12
- **역할**: 모노레포 CI 자동화, 자체 호스팅 GitLab과 GitLab Runner 인프라 구축
- **기술**: GitLab EE, GitLab Runner, Docker Compose, Colima, Tailscale, Amazon S3, AWS IAM, mise, Oxlint, Knip
- **내용**:
  - 변경 영향이 없는 프로젝트를 건너뛰고 단위, 통합, E2E 테스트를 분리 실행하도록 CI 매트릭스 구성
  - CI에서 `mise`로 도구를 관리하고 Oxlint와 Knip으로 정적 분석 실행
  - Docker Compose와 Colima로 GitLab EE를 직접 호스팅하고 Tailscale 사설망으로 접근 제한, 별도 VM에 공용 GitLab Runner 구축
  - 최소 권한 IAM 정책으로 매일 S3에 백업하고 SHA-256 체크섬과 매니페스트로 무결성 검증
- **성과**:
  - 독립 GitLab Runner VM(4 vCPU, 10 GiB)에서 테스트 12,374건을 메모리 부족(OOM) 없이 13분 41초 만에 실행 완료
  - 백업, 무결성 검증, 사전 검사를 거치는 자동 업그레이드 절차를 코드로 표준화하고 백업과 업그레이드 회귀 테스트 시나리오 35개 작성

### 사내 디자인 시스템 구축 및 고객 웹사이트 커뮤니티 개편

- **기간**: 2025-07 ~ 2026-12
- **역할**: 디자인 시스템, 공통 React 라이브러리 구축, 고객 웹사이트와 운영 CMS의 UI 개발
- **기술**: React, Tailwind CSS, Base UI, Storybook, TanStack Query
- **내용**:
  - 서비스 간 UI 일관성을 위해 디자인 토큰과 Form, Dialog, Menu, Select, Listbox 등 공통 컴포넌트 구축
  - 고객 웹사이트 커뮤니티의 카테고리 검색 및 필터, 게시글, 댓글과 대댓글, 멘션 기능 개편
  - 검색 엔진 없이 댓글을 조회하도록 변경하고 TanStack Query 캐시 동기화 개선
  - 초기 운영 CMS에 회원과 배너 관리 화면 구현
- **성과**:
  - 키보드 접근성과 Safari, iOS, Android 환경의 호환성 개선
  - Storybook 문서와 브라우저 컴포넌트 테스트를 갖춘 디자인 시스템을 고객 웹사이트, 운영 CMS, 채팅 UI에 공통 적용
