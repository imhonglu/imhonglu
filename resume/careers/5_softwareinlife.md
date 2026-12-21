[Resume](../README.md) > SoftwareInLife | [한국어](./5_softwareinlife_kr.md)

# SoftwareInLife

- 2021-04-26 ~ 2021-11-12 (6 months)
- Led a three-person frontend team and designed and implemented a design system

## Tech Stack

- TypeScript, JavaScript, React, MobX, Emotion, Storybook, Lerna

## Key Projects

### Next-Generation ERP

- **Period**: 6 months
- **Role**: Frontend lead, core architecture, type system and state management design, and component library development (team of 3)
- **Tech**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **Details**:
  - Analyzed the JavaScript codebase and phased in TypeScript
  - Designed a modular Lerna monorepo to meet the client's ERP maintenance and scalability needs
  - Used MobX and MVC to decouple the frontend from the backend and simplify testing
  - Built a Storybook component library and automated documentation
  - Built a type-safe icon library (SVG -> web font -> typed components)
  - Established code review guidelines and introduced PR reviews and pair programming
- **Impact**:
  - Increased development speed by 30% through greater reuse of design system UI components
  - Improved code quality and cut refactoring costs by adopting TypeScript and refining PR reviews

### React-Based Teams Add-on Performance Optimization

- **Period**: 1 week
- **Role**: Teams Add-on load time optimization for an external client (solo)
- **Tech**: JavaScript, React
- **Details**:
  - Modularized React components and split code with React.lazy and Suspense
  - Lazy-loaded images with Intersection Observer
- **Impact**:
  - Reduced Largest Contentful Paint (LCP) from at least 5 seconds to 200ms or less
  - Improved initial rendering speed and perceived performance
