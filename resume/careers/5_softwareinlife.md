[Resume](../README.md) > SoftwareInLife · [한국어](./5_softwareinlife_kr.md)

# SoftwareInLife

- 2021-04-26 ~ 2021-11-12 (6 months)
- Joined as a frontend developer, led a three-person team, and designed and built a design system

## Tech Stack

- TypeScript, React, MobX, Emotion, Storybook, Lerna

## Key Projects

### Next-Generation ERP

- **Period**: 6 months
- **Role**: Frontend lead, core architecture, type system and state management design, and component library development (team of 3, 60%)
- **Tech**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **Details**:
  - Analyzed the existing JavaScript codebase and introduced TypeScript incrementally to meet client requirements
  - Designed a Lerna monorepo with modular packages to meet the client’s maintainability and scalability requirements
  - Decoupled the frontend from the backend and simplified testing with a MobX-based MVC architecture
  - Automated component documentation with Storybook and built a type-safe icon library (SVG → web font → typed components)
  - Established code review guidelines and introduced PR reviews and pair programming
- **Impact**:
  - Increased development speed by 30% through greater reuse of UI components from the design system
  - Improved code quality and reduced refactoring costs with TypeScript and PR reviews

### React-Based Teams Addon Performance Optimization

- **Period**: 1 week
- **Role**: Teams Addon load time optimization for a client (solo, 100%)
- **Tech**: JavaScript, React
- **Details**:
  - Modularized React components and split code with React.lazy and Suspense
  - Implemented lazy loading for images with Intersection Observer
- **Impact**:
  - Reduced Largest Contentful Paint (LCP) from at least 5 seconds to 200ms or less
  - Improved initial rendering speed and perceived performance
