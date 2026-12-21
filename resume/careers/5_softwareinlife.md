[Resume](../README.md) > SoftwareInLife · [한국어](./5_softwareinlife_kr.md)

# SoftwareInLife

- 2021-04-26 ~ 2021-11-12 (6 months)
- Joined as a frontend developer, led a three-person team, and designed and built a design system.

## Tech Stack

- TypeScript, React, MobX, Emotion, Storybook, Lerna

## Key Projects

### Next-Generation ERP

- **Period**: 6 months
- **Role**: Led a team of 3, designed the core architecture, type system, and state management, and built the component library (60% of development)
- **Tech**: TypeScript, React, MobX, Emotion, Storybook, Lerna
- **Details**:
  - Analyzed the existing JavaScript codebase and introduced TypeScript incrementally
  - Designed a Lerna Monorepo and modularized packages to meet the client’s maintainability and scalability requirements
  - Applied MVC with MobX to decouple the frontend from the backend and simplify testing
  - Automated component documentation with Storybook and built a type-safe icon library (SVG → web font → typed components)
  - Defined code review guidelines and introduced PR reviews and pair programming
- **Impact**:
  - Increased development speed by 30% by making UI components reusable through the design system
  - Improved code quality and reduced refactoring costs with TypeScript and PR reviews

### React-Based Teams Addon Performance Optimization

- **Period**: 1 week
- **Role**: Optimized load times for a client’s Teams Addon (1 developer, 100% contribution)
- **Tech**: JavaScript, React
- **Details**:
  - Modularized components and split code with React.lazy and Suspense
  - Implemented lazy loading for images with Intersection Observer
- **Impact**: Reduced Largest Contentful Paint (LCP) from at least 5 seconds to 200ms or less, improving initial rendering and perceived performance
