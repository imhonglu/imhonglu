[이력서](../README_KR.md) > 아하앤컴퍼니 · [English](./6_ahancompany.md)

# 아하앤컴퍼니

- 2021-11-15 ~ 2024-08-20 (2년 9개월)
- 백엔드 시스템 설계 및 API·핵심 공통 기능 개발

## 주요 기술 스택

- TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, Nx, OpenAPI, AWS ECS, AWS RDS, AWS ElastiCache

## 주요 프로젝트

### Nx 기반 모노레포 도입 및 코드베이스 개선

- **기간**: 10개월
- **역할**: 모노레포 구조 설계, 공통 모듈·API 개발 (4인 팀, 기여 ≥70%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, Nx, OpenAPI, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**:
  - Nx로 코드베이스 통합 및 서비스 모듈화, 공통 기능 구현 및 ERD 설계
  - `xFetch` 기반 캐싱 전략 개선 및 캐시와 DBMS 간 매핑 계층 구현
  - OpenAPI 명세 기반 트랜스파일러로 API SDK 생성·배포 자동화
  - 서드파티 서비스 모킹을 포함한 E2E 테스트 도입 및 핵심 비즈니스 로직의 타입 검사 강화
- **성과**:
  - E2E 테스트 커버리지 95% 이상 달성 및 런타임 오류 최소화
  - 캐싱 최적화로 API 응답 시간 단축 및 데이터 처리 효율 향상
  - SDK 자동화로 백엔드·프론트엔드 간 협업 효율 개선, 타입 검사 강화로 코드 안전성과 개발 생산성 향상

### 오퍼월 광고

- **기간**: 2개월
- **역할**: 광고 데이터 처리 구조 설계, API·보상 시스템 개발 (1인 개발, 기여 100%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**:
  - 광고 트랜잭션·보상 데이터 ERD 설계 및 RESTful API 개발
  - Redis 버퍼로 광고 이벤트 동기화, 복합 인덱스 적용 및 트랜잭션 데이터 검증
  - 토큰 시세 변동을 반영하는 보상 확정 로직 구현
- **성과**:
  - Redis 버퍼로 API 응답 시간 단축, 동시 요청 처리량 증가 및 시스템 부하 감소
  - 토큰 시세 연동으로 광고 보상 정확도 향상

### 전문가 홈페이지·상담

- **기간**: 6개월
- **역할**: 2인 팀에서 ERD 설계 참여, API 개발(≥90%), 서드파티 상담 API 연동용 SDK 개발(100%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**:
  - 전문가 프로필과 상담 데이터 저장·조회를 위한 RESTful API 설계 및 구현
  - OpenAPI 기반 내부 SDK 개발 및 타입 안전한 래퍼 모듈로 요청·응답 모델 통합
- **성과**: 전문가 홈페이지·상담 관리 시스템 구축 및 서드파티 API 연동 방식과 요청 모델 표준화

### 멤버십 정기 결제

- **기간**: 4개월
- **역할**: 3인 팀에서 ERD 설계 참여, 정기 결제 시스템 개발(100%), Redis 기반 좌석 할당·동시성 제어 구현(100%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**:
  - 멤버십·결제 관리용 RESTful API 개발 및 PG사 연동으로 카드 정기 결제 등록·해지·실패 처리
  - 결제 주기 관리, 실패 시 일정 간격 재시도 및 갱신일 자동 조정 구현
  - Redis INCR/DECR 명령으로 좌석 수량을 제어해 동시 결제 시 경쟁 상태 방지
- **성과**: 카드 정기 결제 자동 갱신 및 동시 결제 시 좌석 초과 예약 방지

### 인서비스 광고

- **기간**: 2개월
- **역할**: 2인 팀에서 광고 데이터 모델·ERD 설계 참여, 광고 API 개발(≥70%), 서드파티 광고 플랫폼 연동(100%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**: 지면 광고 노출·운영 및 전문가 프로필 광고 집행 API 개발, 서드파티 플랫폼에서 노출·클릭 데이터 수집
- **성과**: 서비스 내 두 유형의 광고 운영 지원 및 노출·클릭 데이터를 활용한 성과 측정 개선

### TypeScript 도입 및 NestJS 마이그레이션

- **기간**: 6개월
- **역할**: 2인 팀에서 ERD 설계, API 개발(≥70%), 데이터 이전·마이그레이션 스크립트 개발(≥50%)
- **기술**: TypeScript, NestJS, TypeORM, BullJS, PostgreSQL, AWS ECS, AWS RDS, AWS ElastiCache
- **내용**:
  - 레거시 시스템 분석 후 데이터 모델 기반 타입 정의 및 유지보수·확장을 위한 서비스 모듈 재구성
  - TypeORM Query Builder 래퍼로 타입 검사 강화 및 쿼리 최적화, Redis 캐시로 조회 부하 분산
  - 메시징 시스템을 비동기 큐 기반 대량 발송 방식으로 통합하고 서비스 간 공통 인터페이스와 SDK 개발
  - 공통 모듈을 패키지화하고 비공개 npm 레지스트리를 구축해 서비스 간 코드 공유
  - 관리자 대시보드 프로토타입으로 운영·모니터링 기능 검증
- **성과**:
  - API 구조 개선과 캐시 미스율 감소로 응답 시간 100ms 이내로 단축, 동시 접속자 수 3배 이상 증가
  - 타입 검사 강화로 런타임 오류 90% 이상 감소, API 응답 타입을 고정해 클라이언트 오류 감소 및 빌드 시 오류 감지율 향상
  - 비동기 대량 발송으로 메시지 처리 성능 및 서비스 처리량 향상
