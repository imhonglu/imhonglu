[이력서](../README_KR.md) > 소프트웨어인라이프 · [English](./5_softwareinlife.md)

# 소프트웨어인라이프

- 2021-04-26 ~ 2021-11-12 (6개월)
- 프론트엔드 개발자로 합류해 3인 팀 리드 및 디자인 시스템 설계·구축

## 주요 기술 스택

- TypeScript, React, MobX, Emotion, Storybook, Lerna

## 주요 프로젝트

### 차세대 ERP

- **기간**: 6개월
- **역할**: 팀 리드, 핵심 아키텍처·타입 시스템·상태 관리 설계, 컴포넌트 라이브러리 개발 (3인 팀, 개발 기여 60%)
- **기술**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **내용**:
  - 고객 요구사항에 맞춰 기존 JavaScript 코드 분석 후 TypeScript 점진적 도입
  - 유지보수와 확장을 위해 Lerna 기반 모노레포 설계 및 패키지 모듈화
  - MobX 기반 MVC 패턴으로 프론트엔드와 백엔드 간 의존성 분리 및 테스트 용이성 개선
  - Storybook 기반 컴포넌트 문서화 자동화 및 타입 안전성을 갖춘 아이콘 라이브러리 개발 (SVG → 웹 폰트 → 타입 지원 컴포넌트)
  - 코드 리뷰 지침 수립 및 PR 리뷰·페어 프로그래밍 도입
- **성과**:
  - 디자인 시스템으로 UI 컴포넌트 재사용성을 높여 개발 속도 30% 향상
  - TypeScript와 PR 리뷰로 코드 품질 향상 및 리팩터링 비용 절감

### React 기반 Teams Addon 성능 개선

- **기간**: 1주일
- **역할**: 외주 고객사의 Teams Addon 로딩 성능 최적화 (1인 개발, 기여 100%)
- **기술**: JavaScript, React
- **내용**:
  - React.lazy와 Suspense로 컴포넌트 모듈화 및 코드 분할
  - Intersection Observer로 이미지 지연 로딩 구현
- **성과**: LCP(Largest Contentful Paint)를 5초 이상에서 200ms 이하로 단축해 초기 렌더링 속도와 사용자 체감 성능 개선
