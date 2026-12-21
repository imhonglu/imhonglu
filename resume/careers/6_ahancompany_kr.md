[이력서](../README_KR.md) > 아하앤컴퍼니 | [English](./6_ahancompany.md)

# 아하앤컴퍼니

- 2021-11-15 ~ 2024-08-20 (2년 9개월)
- 월간 활성 사용자 1천만 명 이상인 서비스의 백엔드 시스템 설계와 API, 핵심 공통 기능 개발

## 주요 기술 스택

- TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache

## 주요 프로젝트

### Nx 기반 모노레포 도입 및 코드베이스 개선

- **기간**: 10개월
- **역할**: Nx 모노레포 설계 및 구축, 공통 모듈과 API 개발 (4인 팀)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Nx, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 코드베이스를 Nx 모노레포로 통합하고 각 서비스를 모듈화해 공통 기능 공유
  - ERD 설계 및 캐시와 DBMS 간 매핑 계층 구현
  - `xFetch`로 캐싱 전략 개선
  - OpenAPI 명세에서 API SDK를 자동으로 생성하고 배포하는 트랜스파일러 개발
  - 서드파티 서비스를 모킹한 E2E 테스트 도입과 핵심 비즈니스 로직의 타입 시스템 강화
- **성과**:
  - E2E 테스트 커버리지 95% 이상 달성 및 런타임 오류 최소화
  - 타입 시스템 강화로 코드 안전성 및 개발 생산성 향상
  - 캐싱 최적화로 API 응답 시간 단축 및 데이터 처리 효율 향상
  - SDK 생성과 배포를 자동화해 백엔드와 프론트엔드 간 협업 효율 개선

### 오퍼월 광고

- **기간**: 2개월
- **역할**: 광고 데이터 처리 구조 설계, API 및 보상 시스템 개발 (1인 개발)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 광고 트랜잭션과 보상 데이터 ERD 설계 및 관리용 RESTful API 개발
  - Redis 버퍼로 광고 이벤트와 거래 데이터 동기화
  - 광고 트랜잭션 데이터 검증 및 복합 인덱스 적용
  - 토큰 시세 변동을 반영한 보상 확정 로직 구현
- **성과**:
  - Redis 버퍼 도입으로 API 응답 시간 단축, 시스템 부하 감소 및 동시 요청 처리량 증가
  - 토큰 시세 연동으로 광고 보상 정확도 향상

### 전문가 홈페이지 및 상담

- **기간**: 6개월
- **역할**: ERD 공동 설계, API 개발, 서드파티 상담 API 연동용 SDK 개발 (2인 팀)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, OpenAPI, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 전문가 프로필과 상담 데이터를 저장하고 조회하는 RESTful API 설계와 구현
  - OpenAPI 명세로 만든 내부 SDK에 타입 안전성을 갖춘 래퍼를 적용해 요청과 응답 모델 통합
- **성과**:
  - 전문가 홈페이지 및 상담 관리 시스템 구축
  - 서드파티 API 연동 방식과 요청 모델 표준화

### 구독형 멤버십 시스템 구축

- **기간**: 4개월
- **역할**: ERD 공동 설계, 정기 결제 시스템 개발, Redis 기반 좌석 할당 및 동시성 제어 구현 (3인 팀)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 멤버십 및 결제 관리용 RESTful API 개발
  - PG사와 연동해 카드 정기 결제 등록, 해지, 실패 처리
  - 결제 주기별 갱신일 자동 조정 및 결제 실패 시 일정 간격 재시도 구현
  - Redis INCR/DECR로 좌석 수를 조정해 동시 결제 시 경쟁 상태 방지
- **성과**:
  - 카드 정기 결제 갱신 자동화
  - Redis를 활용한 동시 결제 안정화 및 좌석 초과 예약 방지

### 서비스 내 광고

- **기간**: 2개월
- **역할**: 광고 데이터 모델과 ERD 공동 설계, 광고 API 개발, 서드파티 광고 플랫폼 연동 (2인 팀)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 지면 광고 노출과 운영, 전문가 프로필 광고 집행용 API 개발
  - 서드파티 플랫폼에서 노출 및 클릭 데이터 수집
- **성과**:
  - 서비스 내 두 유형의 광고 운영 지원
  - 광고 성과 분석에 활용할 노출 및 클릭 지표 제공

### TypeScript 도입 및 NestJS 마이그레이션

- **기간**: 6개월
- **역할**: ERD 설계, API 개발, 데이터 이전과 마이그레이션 스크립트 작성 (2인 팀)
- **기술**: TypeScript, NestJS, TypeORM, Bull, PostgreSQL, Redis, Amazon ECS, Amazon RDS, Amazon ElastiCache
- **내용**:
  - 레거시 시스템을 분석해 데이터 모델별 타입을 정의하고 유지보수와 확장이 쉽도록 서비스 모듈 재구성
  - 타입 안전성을 높이는 TypeORM Query Builder 래퍼 개발, 쿼리 최적화, Redis 캐싱으로 조회 부하 분산
  - 대량 메시지 발송을 비동기 큐로 통합하고 서비스 간 메시지 전송에 쓰는 공통 인터페이스와 SDK 개발
  - 서비스 간에 코드를 공유할 수 있도록 공통 모듈을 패키지로 묶고 비공개 npm 레지스트리 구축
  - 관리자 대시보드 프로토타입으로 운영 및 모니터링 기능 검증
- **성과**:
  - Redis 캐싱 및 쿼리 최적화로 캐시 미스율을 낮추고 API 구조를 개선해 응답 시간 100ms 이내로 단축, 동시 접속자 수 3배 이상 증가
  - 타입 시스템 강화로 런타임 오류 90% 이상 감소, API 응답 타입 강제 적용으로 클라이언트 오류 감소 및 빌드 시 오류 감지율 향상
  - 비동기 대량 발송으로 메시지 처리 성능과 서비스 처리량 향상
