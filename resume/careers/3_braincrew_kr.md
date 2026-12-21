[이력서](../README_KR.md) > 브레인크루 · [English](./3_braincrew.md)

# 브레인크루

- 2018-12-10 ~ 2020-07-01 (1년 6개월)
- 초기 개발자로 합류해 서비스 2개 출시 및 인프라 설계·운영 총괄

## 주요 기술 스택

- React, MobX, styled-components, react-beautiful-dnd, react-helmet, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit

## 주요 프로젝트

### 런어데이 출시 및 운영 (서비스 종료)

- **기간**: 10개월
- **역할**: 2인 팀에서 프론트엔드 개발(≥80%), API 개발(100%), CI/CD 구축 및 운영 자동화(100%)
- **기술**: React, MobX, styled-components, react-helmet, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD 설계 및 데이터 모델 정의
  - JWT 기반 RESTful API 설계 및 구현, 디렉터리 기반 동적 라우팅과 미들웨어 기반 인증·권한 관리 적용
  - AWS CodePipeline, CodeDeploy, CodeBuild로 CI/CD 파이프라인 구축 및 운영
  - Google·Naver OAuth 2.0 소셜 로그인 연동 및 JWT 기반 사용자 인증 구현
  - MobX 기반 상태 관리 및 렌더링 최적화, 중첩 스토어 구조로 데이터 의존성 최소화 및 캐싱 최적화
  - 강사·학습자 대시보드 개발 및 운영
    - PG사 결제 시스템 연동 및 결제 상태 관리 기능 구현
    - 사용자별 학습 진도 관리 및 이벤트 기반 알림 기능 구현
  - Quill.js 기반 커스텀 에디터 개발 및 클립보드 제어 개선
    - 붙여넣은 마크업과 속성에서 안전하지 않은 요소 제거
    - 이미지 미리보기에 Base64 변환 적용, API 요청 시 이미지 업로드
- **성과**:
  - 온·오프라인 강의와 강사·학습자 간 실시간 피드백을 지원하는 교육 플랫폼 출시 및 운영
  - 사업적 결정으로 서비스 종료

### 레터플러스 출시 및 운영 (서비스 종료)

- **기간**: 6개월
- **역할**: 2인 팀에서 프론트엔드 개발(≥80%), API 개발(100%), CI/CD 구축 및 운영 자동화(100%)
- **기술**: React, MobX, styled-components, react-beautiful-dnd, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **내용**:
  - ERD 설계 및 데이터 모델 정의
  - JWT 기반 RESTful API 설계 및 구현, 디렉터리 기반 동적 라우팅과 미들웨어 기반 인증·권한 관리 적용
  - AWS CodePipeline, CodeDeploy, CodeBuild로 CI/CD 파이프라인 구축 및 운영
  - react-beautiful-dnd로 드래그 앤 드롭 방식의 뉴스레터 템플릿 편집 기능 개발
  - AWS SES와 외부 API를 활용한 SMS·이메일 발송 시스템 구축
  - 수신자 관리 및 Excel·CSV 가져오기·내보내기 기능 구현
  - 이메일 클라이언트별 레이아웃 및 스타일 호환성 최적화
- **성과**:
  - 학원 교육 소식을 선별해 모바일 뉴스레터를 제작·발송하는 플랫폼 출시 및 안정적 운영
  - 사업적 결정으로 서비스 종료
