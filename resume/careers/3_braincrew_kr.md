[이력서](../README_KR.md) > 브레인크루 | [English](./3_braincrew.md)

# 브레인크루

- 2018-12-10 ~ 2020-07-01 (1년 6개월)
- 초기 개발자로 합류해 서비스 2개를 출시하고 인프라 설계와 운영 총괄

## 주요 기술 스택

- React, MobX, styled-components, react-beautiful-dnd, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit

## 주요 프로젝트

### 런어데이 출시 및 운영 (서비스 종료)

- **기간**: 10개월
- **역할**: 프론트엔드와 API 개발, CI/CD 구축, 운영 자동화 (2인 팀)
- **기술**: React, MobX, styled-components, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD를 작성하고 디렉터리 기반 동적 라우팅과 JWT 인증, 권한 관리 미들웨어를 갖춘 RESTful API 구현, Google과 Naver OAuth 2.0 로그인 연동
  - MobX 중첩 스토어로 렌더링과 캐싱을 최적화해 강사와 학습자 대시보드, 학습 진도 관리, PG 결제 상태 관리, 이벤트 알림 구현
  - Quill.js 커스텀 에디터에 마크업과 속성 정제, Base64 이미지 미리보기와 API 요청 시점 업로드, 클립보드 처리 개선 적용
  - AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild 기반 CI/CD 파이프라인 구축 및 운영
- **성과**:
  - 학습 진도 관리와 강사, 학습자 간 실시간 피드백을 지원하는 온/오프라인 강의 플랫폼 출시 및 운영 (사업상 결정으로 서비스 종료)

### 레터플러스 출시 및 운영 (서비스 종료)

- **기간**: 6개월
- **역할**: 프론트엔드와 API 개발, CI/CD 구축, 운영 자동화 (2인 팀)
- **기술**: React, MobX, styled-components, react-beautiful-dnd, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD를 작성하고 JWT 인증과 권한 관리 미들웨어를 갖춘 RESTful API 설계 및 구현
  - react-beautiful-dnd로 드래그 앤 드롭 뉴스레터 편집기 개발, 이메일 클라이언트 간 호환성 개선, Excel/CSV 가져오기와 내보내기를 지원하는 수신자 관리 구현
  - AWS에서 CI/CD 파이프라인을 구축해 운영하고 Amazon SES와 외부 API로 SMS와 이메일 발송 시스템 구현
- **성과**:
  - 학원 교육 소식을 선별해 모바일 뉴스레터로 제작하고 발송할 수 있는 플랫폼을 출시해 안정적으로 운영 (사업상 결정으로 서비스 종료)
