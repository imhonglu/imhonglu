[이력서](../README_KR.md) > 브레인크루 · [English](./3_braincrew.md)

# 브레인크루

- 2018-12-10 ~ 2020-07-01 (1년 6개월)
- 초기 개발자로서 서비스 2개 출시 및 인프라 설계·운영 총괄

## 주요 기술 스택

- React, MobX, styled-components, react-beautiful-dnd, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit

## 주요 프로젝트

### 런어데이 출시 및 운영 (서비스 종료)

- **기간**: 10개월
- **역할**: 프론트엔드·API 개발 및 CI/CD 구축·운영 자동화 (2명, FE ≥80% · API 100% · CI/CD·운영 자동화 100%)
- **기술**: React, MobX, styled-components, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD 설계, 데이터 모델 정의 및 JWT 기반 RESTful API 설계·구현 (디렉터리 기반 동적 라우팅 적용)
  - Google·Naver OAuth 2.0 소셜 로그인 연동 및 JWT 기반 사용자 인증·권한 관리 미들웨어 구현
  - AWS CodePipeline·AWS CodeDeploy·AWS CodeBuild 기반 CI/CD 파이프라인 구축·운영
  - MobX 중첩 스토어로 상태 관리 및 데이터 의존성 최소화, 캐싱·렌더링 최적화
  - PG사 결제 연동, 결제 상태·학습자별 진도 관리, 이벤트 기반 알림을 지원하는 강사·학습자용 대시보드 개발·운영
  - Quill.js 커스텀 에디터 개발 및 클립보드 처리 개선 (붙여넣기 시 마크업·속성의 유해 요소 제거, Base64 이미지 미리보기 및 API 요청 시 이미지 업로드)
- **성과**:
  - 강사·학습자 간 실시간 피드백을 지원하는 온·오프라인 강의용 교육 플랫폼 출시·운영 (사업상 결정으로 서비스 종료)

### 레터플러스 출시 및 운영 (서비스 종료)

- **기간**: 6개월
- **역할**: 프론트엔드·API 개발 및 CI/CD 구축·운영 자동화 (2명, FE ≥80% · API 100% · CI/CD·운영 자동화 100%)
- **기술**: React, MobX, styled-components, react-beautiful-dnd, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD 설계, 데이터 모델 정의 및 JWT 기반 RESTful API 설계·구현 (디렉터리 기반 동적 라우팅과 인증·권한 관리 미들웨어 적용)
  - AWS CodePipeline·AWS CodeDeploy·AWS CodeBuild 기반 CI/CD 파이프라인 구축·운영
  - react-beautiful-dnd 기반 드래그 앤 드롭 뉴스레터 템플릿 편집기 개발 및 이메일 클라이언트별 레이아웃·스타일 호환성 최적화
  - Excel·CSV 가져오기·내보내기를 지원하는 수신자 관리 기능 구현
  - Amazon SES와 외부 API 기반 SMS·이메일 발송 시스템 구축
- **성과**:
  - 학원 교육 소식 선별과 모바일 뉴스레터 제작·발송을 위한 플랫폼 출시·안정적 운영 (사업상 결정으로 서비스 종료)
