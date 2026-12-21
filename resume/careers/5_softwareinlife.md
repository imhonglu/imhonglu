[Resume](../README.md) > SoftwareInLife · [한국어](./5_softwareinlife_kr.md)

# SoftwareInLife

- 2021-04-26 ~ 2021-11-12 (6 months)
- Joined as a frontend developer, led a three-person team, and designed and built a design system

## Tech Stack

- TypeScript, JavaScript, React, MobX, Emotion, Storybook, Lerna

## Key Projects

### Next-Generation ERP

- **Period**: 6 months
- **Role**: Frontend lead, core architecture, type system and state management design, and component library development (3 engineers, development 60%)
- **Tech**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **Details**:
  - Analyzed the existing JavaScript codebase and introduced TypeScript incrementally
  - Designed a Lerna monorepo with modular packages to meet the client's requirements for ERP maintainability and scalability
  - Decoupled the frontend from the backend and simplified testing with a MobX-based MVC architecture
  - Developed a component library with Storybook and automated its documentation
  - Built a type-safe icon library (SVG → web font → typed components)
  - Established code review guidelines and introduced PR reviews and pair programming
- **Impact**:
  - Increased development speed by 30% through greater reuse of UI components from the design system
  - Improved code quality and reduced refactoring costs through TypeScript adoption and PR review process improvements

### React-Based Teams Add-on Performance Optimization

- **Period**: 1 week
- **Role**: Teams Add-on load time optimization for an external client (solo, 100%)
- **Tech**: JavaScript, React
- **Details**:
  - Modularized React components and split code with React.lazy and Suspense
  - Implemented lazy loading for images with Intersection Observer
- **Impact**:
  - Reduced Largest Contentful Paint (LCP) from at least 5 seconds to 200ms or less
  - Improved initial rendering speed and perceived performance
