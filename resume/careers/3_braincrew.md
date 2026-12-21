[Resume](../README.md) > BrainCrew · [한국어](./3_braincrew_kr.md)

# BrainCrew

- 2018-12-10 ~ 2020-07-01 (1 year 6 months)
- Joined as an early developer, launched two services, and oversaw infrastructure design and operations.

## Tech Stack

- React, MobX, styled-components, react-beautiful-dnd, react-helmet, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit

## Key Projects

### LearnADay (Discontinued)

- **Period**: 10 months
- **Role**: Handled frontend development (≥80%), API development (100%), and CI/CD setup and operations automation (100%) on a team of 2.
- **Tech**: React, MobX, styled-components, react-helmet, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **Details**:
  - Designed the ERD and defined data models.
  - Designed and implemented JWT-based RESTful APIs with directory-based dynamic routing and middleware for authentication and authorization.
  - Built and operated a CI/CD pipeline with AWS CodePipeline, CodeDeploy, and CodeBuild.
  - Integrated Google and Naver OAuth 2.0 sign-in with JWT-based user authentication.
  - Managed state and optimized rendering with MobX. Used nested stores to minimize data dependencies and optimize caching.
  - Built and operated instructor and learner dashboards.
    - Integrated a payment gateway and implemented payment status tracking.
    - Implemented individual learning progress tracking and event-based notifications.
  - Built a custom Quill.js editor and improved clipboard handling.
    - Sanitized pasted markup and attributes.
    - Converted image sources to Base64 for previews and triggered uploads during API requests.
- **Impact**:
  - Launched and operated an education platform supporting online and in-person classes and real-time feedback between instructors and learners.
  - Discontinued the service following a business decision.

### LetterPlus (Discontinued)

- **Period**: 6 months
- **Role**: Handled frontend development (≥80%), API development (100%), and CI/CD setup and operations automation (100%) on a team of 2.
- **Tech**: React, MobX, styled-components, react-beautiful-dnd, Webpack, AWS S3, AWS CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **Details**:
  - Designed the ERD and defined data models.
  - Designed and implemented JWT-based RESTful APIs with directory-based dynamic routing and middleware for authentication and authorization.
  - Built and operated a CI/CD pipeline with AWS CodePipeline, CodeDeploy, and CodeBuild.
  - Built a drag-and-drop newsletter template editor with react-beautiful-dnd.
  - Built an SMS and email delivery system with AWS SES and external APIs.
  - Implemented recipient management with Excel and CSV import and export.
  - Optimized layout and style compatibility across email clients.
- **Impact**:
  - Launched and reliably operated a platform for curating news from educational institutions and creating and sending mobile newsletters.
  - Discontinued the service following a business decision.
