[이력서](../README_KR.md) > 아하앤컴퍼니 · [English](./6_ahancompany.md)

# 아하앤컴퍼니

- 2021-11-15 ~ 2024-08-20 (2년 9개월)
- 백엔드 시스템 설계 및 API·핵심 공통 기능 개발

## 주요 기술 스택

- TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache

## 주요 프로젝트

### Nx 기반 모노레포 도입 및 코드베이스 개선

- **기간**: 10개월
- **역할**: Nx 모노레포 아키텍처 설계·구현, 공통 모듈·API 개발 (4명, API 개발 ≥70%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - Nx 모노레포 설계·구현을 통한 코드베이스 통합, 서비스 모듈화 및 공통 기능 구현
  - ERD 설계 및 캐시와 DBMS 간 매핑 계층 구현
  - `xFetch` 기반 캐싱 전략 개선
  - OpenAPI 명세에서 API SDK를 자동 생성·배포하는 트랜스파일러 개발
  - 서드파티 서비스 모킹 기반 E2E 테스트 도입 및 핵심 비즈니스 로직의 타입 시스템 강화
- **성과**:
  - E2E 테스트 커버리지 95% 이상 달성 및 런타임 오류 최소화
  - 타입 시스템 강화로 코드 안전성 및 개발 생산성 향상
  - 캐싱 최적화로 API 응답 시간 단축 및 데이터 처리 효율 향상
  - SDK 생성·배포 자동화로 백엔드·프론트엔드 간 협업 효율 개선

### 오퍼월 광고

- **기간**: 2개월
- **역할**: 광고 데이터 처리 구조 설계, API·보상 시스템 개발 (1인, 기여 100%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 광고 트랜잭션·보상 데이터 ERD 설계 및 관리용 RESTful API 개발
  - Redis 버퍼를 통한 광고 이벤트·거래 데이터 동기화
  - 광고 트랜잭션 데이터 검증 및 복합 인덱스 적용
  - 토큰 시세 변동을 반영한 보상 확정 로직 구현
- **성과**:
  - Redis 버퍼 도입으로 API 응답 시간 단축, 동시 요청 처리량 증가 및 시스템 부하 감소
  - 토큰 시세 연동으로 광고 보상 정확도 향상

### 전문가 홈페이지·상담

- **기간**: 6개월
- **역할**: ERD 공동 설계, API·서드파티 상담 API 연동용 SDK 개발 (2명, API ≥90% · SDK 100%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 전문가 프로필·상담 데이터 저장·조회용 RESTful API 설계·구현
  - OpenAPI 명세 기반 내부 SDK 개발 및 타입 안전성을 갖춘 래퍼 모듈로 요청·응답 모델 통합
- **성과**:
  - 전문가 홈페이지·상담 관리 시스템 구축
  - 서드파티 API 연동 방식과 요청 모델 표준화

### 구독형 멤버십 시스템 구축

- **기간**: 4개월
- **역할**: ERD 공동 설계, 정기 결제 시스템 개발, Redis 기반 좌석 할당·동시성 제어 구현 (3명, 정기 결제 100% · 좌석 할당·동시성 100%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 멤버십·결제 관리용 RESTful API 개발
  - 카드 정기 결제 등록·해지·실패 처리를 위한 PG사 연동
  - 결제 주기 관리, 결제 실패 시 일정 간격 재시도 및 갱신일 자동 조정 로직 구현
  - Redis INCR/DECR 명령을 이용한 좌석 수량 제어로 동시 결제 시 경쟁 상태 방지
- **성과**:
  - 카드 정기 결제 갱신 자동화
  - Redis를 활용한 동시 결제 안정화 및 좌석 초과 예약 방지

### 서비스 내 광고

- **기간**: 2개월
- **역할**: 광고 데이터 모델·ERD 공동 설계, 광고 API 개발, 서드파티 광고 플랫폼 연동 (2명, API ≥70% · 플랫폼 연동 100%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 지면 광고 노출·운영 및 전문가 프로필 광고 집행용 API 개발
  - 서드파티 플랫폼에서 노출·클릭 데이터 수집
- **성과**:
  - 서비스 내 두 유형의 광고 운영 지원
  - 노출·클릭 데이터 수집으로 광고 성과 데이터 분석·활용 지원

### TypeScript 도입 및 NestJS 마이그레이션

- **기간**: 6개월
- **역할**: ERD 설계, API 개발, 데이터 이전 및 마이그레이션 스크립트 개발 (2명, API ≥70% · 데이터 이전·스크립트 개발 ≥50%)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 레거시 시스템 분석을 바탕으로 데이터 모델별 타입 정의 및 유지보수성·확장성을 위한 서비스 모듈 재구성
  - 타입 안전성을 높이는 TypeORM Query Builder 래퍼 개발, 쿼리 최적화 및 Redis 캐싱을 통한 조회 부하 분산
  - 비동기 큐 기반 대량 발송 방식으로 메시징 시스템 통합 및 서비스 간 메시징용 공통 인터페이스·SDK 개발
  - 서비스 간 코드 공유를 위한 공통 모듈 패키지화 및 비공개 npm 레지스트리 구축
  - 관리자 대시보드 프로토타입으로 운영·모니터링 기능 검증
- **성과**:
  - Redis 캐싱·쿼리 최적화, 캐시 미스율 감소 및 API 구조 개선으로 API 응답 시간 100ms 이내로 단축 및 동시 접속자 수 3배 이상 증가
  - 타입 시스템 강화로 런타임 오류 90% 이상 감소, API 응답 타입 강제로 클라이언트 오류 감소 및 빌드 시 오류 감지율 향상
  - 비동기 대량 발송으로 메시지 처리 성능과 서비스 처리량 향상
