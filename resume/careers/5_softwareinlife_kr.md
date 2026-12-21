[이력서](../README_KR.md) > 소프트웨어인라이프 | [English](./5_softwareinlife.md)

# 소프트웨어인라이프

- 2021-04-26 ~ 2021-11-12 (6개월)
- 프론트엔드 3인 팀 리드, 디자인 시스템 설계와 구축

## 주요 기술 스택

- TypeScript, JavaScript, React, MobX, Emotion, Storybook, Lerna

## 주요 프로젝트

### 차세대 ERP

- **기간**: 6개월
- **역할**: 프론트엔드 팀 리드, 핵심 아키텍처, 타입 시스템, 상태 관리 설계, 컴포넌트 라이브러리 개발 (3인 팀)
- **기술**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **내용**:
  - JavaScript 코드 분석 후 TypeScript 점진적 도입
  - 고객의 ERP 유지보수와 확장 요구에 맞춰 Lerna 모노레포 설계 및 패키지 모듈화
  - MobX와 MVC 패턴으로 프론트엔드와 백엔드 간 결합도를 낮추고 테스트 간소화
  - Storybook으로 컴포넌트 라이브러리를 만들고 문서화 자동화
  - 타입 안전성을 갖춘 아이콘 라이브러리 구축 (SVG -> 웹 폰트 -> 타입 지원 컴포넌트)
  - 코드 리뷰 기준을 정하고 PR 리뷰와 페어 프로그래밍 도입
- **성과**:
  - 디자인 시스템의 UI 컴포넌트를 더 많이 재사용해 개발 속도 30% 향상
  - TypeScript 도입과 PR 리뷰 절차 개선으로 코드 품질 향상 및 리팩터링 비용 절감

### React 기반 Teams Add-on 성능 개선

- **기간**: 1주일
- **역할**: 외부 고객사 Teams Add-on 로딩 시간 최적화 (1인 개발)
- **기술**: JavaScript, React
- **내용**:
  - React 컴포넌트를 모듈화하고 React.lazy와 Suspense로 코드 분할
  - Intersection Observer로 이미지 지연 로딩 구현
- **성과**:
  - LCP(Largest Contentful Paint)를 5초 이상에서 200ms 이하로 단축
  - 초기 렌더링 속도와 사용자 체감 성능 개선
