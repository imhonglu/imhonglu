[Resume](../README.md) > BrainCrew · [한국어](./3_braincrew_kr.md)

# BrainCrew

- 2018-12-10 ~ 2020-07-01 (1 year 6 months)
- Joined as an early developer, launched two services, and oversaw infrastructure design and operations

## Tech Stack

- React, MobX, styled-components, react-beautiful-dnd, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit

## Key Projects

### LearnADay Launch and Operation (Discontinued)

- **Period**: 10 months
- **Role**: Frontend and API development, CI/CD setup, and operations automation (2 engineers, FE ≥80% · API 100% · CI/CD & ops automation 100%)
- **Tech**: React, MobX, styled-components, React Helmet, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **Details**:
  - Created an entity-relationship diagram (ERD), defined data models, and designed and implemented RESTful APIs with JWT authentication and directory-based dynamic routing
  - Integrated Google and Naver OAuth 2.0 sign-in and implemented middleware for JWT authentication and access control
  - Built and operated a CI/CD pipeline with AWS CodePipeline, AWS CodeDeploy, and AWS CodeBuild
  - Minimized data dependencies and optimized caching and rendering through state management with nested MobX stores
  - Built and operated instructor and learner dashboards with payment gateway integration, payment status and individual progress tracking, and event-based notifications
  - Built a custom Quill.js editor and improved clipboard handling by sanitizing pasted markup and attributes, previewing images in Base64, and uploading images on API requests
- **Impact**:
  - Launched and operated a platform for online and in-person classes with real-time feedback between instructors and learners (later discontinued for business reasons)

### LetterPlus Launch and Operation (Discontinued)

- **Period**: 6 months
- **Role**: Frontend and API development, CI/CD setup, and operations automation (2 engineers, FE ≥80% · API 100% · CI/CD & ops automation 100%)
- **Tech**: React, MobX, styled-components, react-beautiful-dnd, webpack, Amazon S3, Amazon CloudFront, Express, Sequelize, MariaDB, AWS Elastic Beanstalk, Amazon SES, AWS CodePipeline, AWS CodeDeploy, AWS CodeBuild, AWS CodeCommit
- **Details**:
  - Created an entity-relationship diagram (ERD), defined data models, and designed and implemented RESTful APIs with directory-based dynamic routing and middleware for JWT authentication and access control
  - Built and operated a CI/CD pipeline with AWS CodePipeline, AWS CodeDeploy, and AWS CodeBuild
  - Built a drag-and-drop newsletter template editor with react-beautiful-dnd and optimized layouts and styles for compatibility across email clients
  - Implemented recipient management with Excel and CSV import and export
  - Built an SMS and email delivery system with Amazon SES and external APIs
- **Impact**:
  - Launched and reliably operated a platform for curating news from private academies and creating and sending mobile newsletters (later discontinued for business reasons)
