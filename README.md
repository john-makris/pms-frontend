# Presence Management System — Frontend

*University Management System Portfolio Project*

![Angular](https://img.shields.io/badge/Angular-12.0.5-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-4.2.4-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Angular Material](https://img.shields.io/badge/Angular%20Material-12.2.13-673AB7?style=flat-square) ![RxJS](https://img.shields.io/badge/RxJS-6.6.7-B7178C?style=flat-square&logo=reactivex&logoColor=white)

![Reactive Forms](https://img.shields.io/badge/Angular-Reactive%20Forms-DD0031?style=flat-square) ![Angular Router](https://img.shields.io/badge/Angular-Router-DD0031?style=flat-square) ![Flex Layout](https://img.shields.io/badge/Flex--Layout-12.0.0--beta.34-673AB7?style=flat-square) ![Moment](https://img.shields.io/badge/Moment.js-2.29.1-475569?style=flat-square)

![npm](https://img.shields.io/badge/npm-Lockfile-CB3837?style=flat-square&logo=npm&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Multi--stage-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-Reverse%20proxy-009639?style=flat-square&logo=nginx&logoColor=white) ![Jasmine](https://img.shields.io/badge/Jasmine-3.8.0-8A4182?style=flat-square&logo=jasmine&logoColor=white) ![Karma](https://img.shields.io/badge/Karma-6.3.4-475569?style=flat-square)

![Original Development — No AI](https://img.shields.io/badge/Original%20Development-No%20AI-475569?style=flat-square)

### 🌟 Independently designed. Hand-written code. Built from the ground up. No AI-assisted development.

**One developer. One undergraduate thesis. A complete client-side implementation.**

- 👨‍💻 **Solo development** — Developed by [Ioannis Makris](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/) as the client-side companion to the thesis backend.
  - ⏱️ **~1,500 hours of individual engineering effort** — Frontend only, including learning Angular, TypeScript and the associated technologies for the first time, requirements analysis, application design, technical decision-making, implementation and debugging. I learned, designed and built the application iteratively as I developed my skills. Backend development and thesis writing are excluded from this estimate.
- 💻 **17,436 lines of TypeScript across 212 non-test source files**, including comments and blank lines.
- ⚙️ **64 Angular components, 30 service files and 11 custom data source files** supporting academic and attendance workflows.
- 🧠 **Engineering from the ground up** — From requirements and UML modelling to component design, reactive forms, API integration and role-aware interfaces.
- 🎓 **A milestone in my engineering journey** — A record of the technical skills developed during my undergraduate studies.

*Built through learning, experimentation and persistence.*

The engineering effort is an owner-provided estimate, not a measured timesheet record. The original application was developed without AI-generated application code or AI-assisted software development, as attested by the author. This statement does not extend to subsequent portfolio documentation, translations, presentation materials or deployment assistance.

## 📖 Overview

🎓 The **Presence Management System (PMS)** frontend is an Angular single-page application developed by [Ioannis Makris](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/) as part of an undergraduate thesis at **Harokopio University in 2022**.

🏛️ It provides interfaces for academic administration, teaching organization, student attendance and absence justification workflows.

📦 This repository contains the original client-side application and its container build configuration.

🔗 The broader **University Management System (UMS)** portfolio presents this frontend together with its companion [backend](https://github.com/john-makris/pms-backend).

*This is an academic project, not a production-certified university service.*

## 🌐 Protected Deployment & Demo Access Status

In 2026, the original application was deployed as [FlexUMS](https://auth.flexums.com/), a protected, self-hosted portfolio demonstration environment on a Raspberry Pi running Ubuntu Linux. The Angular frontend, Spring Boot backend and MySQL database are orchestrated using Docker Compose. Nginx, Authelia and Tailscale support controlled access and private administration.

[![Protected Deployment — Demo Access Pending](https://img.shields.io/badge/Protected%20Deployment-Demo%20Access%20Pending-475569?style=for-the-badge)](https://auth.flexums.com/)

Functional deployment and external accessibility were verified during the deployment workstream. Demonstration access is currently pending final security and demo account validation. For project-related inquiries, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/).

See the [central showcase](https://github.com/john-makris/university-management-system) for the application and deployment architecture diagrams. The 2026 deployment is distinct from the original 2022 software development.

## ✨ Features

- 🏛️ Academic administration: schools, departments, courses, semesters and course schedules.
- 📚 Teaching organization: lectures, lecture types, rooms, class groups and class sessions.
- 👥 User management, teacher selection and student group enrollment.
- 📋 Student attendance declarations and attendance record management.
- 📝 Absence justification requests with pending, approved and rejected states.
- 📂 CSV and Excel (.xlsx) file submission for student accounts and course schedule enrollment.
- 🔎 API-driven pagination, sorting and filtering through Angular Material tables and custom CDK data sources.
- 🧩 Reactive Forms, domain-specific validation, password matching and automatic class group end-time calculation.
- 🎨 Angular Material dialogs, responsive layout directives, progress indicators and centralized snackbar notifications.
- 🔐 Role-aware navigation, bearer token authentication, refresh handling, profile details and password change interfaces.

These features describe source-level implementation. The protected deployment has been functionally verified, but comprehensive feature-level runtime testing and security acceptance remain pending.

## ⚙️ Technical Engineering Highlights

Feature-based Angular NgModules, responsive master-detail layouts and nested routed views support resource navigation. Custom CDK DataSources use RxJS BehaviorSubjects for resource data, pagination metadata and loading state. Reusable entity selection dialogs, domain-specific validators and centralized snackbar notifications support consistent interactions. **Custom Authentication and Token Handling** uses authentication services, route guards and HTTP interceptors; client-side controls do not substitute for backend authorization.

## 👥 User roles

| Role | Identifier | Intended responsibilities |
| --- | --- | --- |
| Administrator | `ROLE_ADMIN` | Manage users and academic resources, import students and organize course offerings. |
| Teacher | `ROLE_TEACHER` | Organize lectures, groups and class sessions and manage attendance. |
| Student | `ROLE_STUDENT` | Select groups, declare attendance and submit absence justification requests. |
| Secretary | `ROLE_SECRETARY` | Review and evaluate absence justification requests. |

The table summarizes intended workflows, not an exhaustive or tested permission matrix. Client-side guards and navigation do not replace backend authorization.

## 🛠️ Technology stack

| Technology | Version / purpose |
| --- | --- |
| Angular / Angular CLI | 12.0.5 |
| TypeScript | 4.2.4 |
| Angular Material / CDK | 12.2.13 |
| Angular Flex-Layout | 12.0.0-beta.34 |
| RxJS | 6.6.7 |
| Moment.js | 2.29.1 |
| Angular Material datetime picker | 6.0.3 |
| ngx-mat-timepicker | 12.1.0 |
| Angular Router / Reactive Forms | Navigation and form state |
| Angular HttpClient | REST API communication |
| Angular DevKit build tooling | 12.2.16 |
| npm | Dependency management, lockfile v2 |
| Docker / Nginx | Multi-stage build and static hosting |
| Jasmine / Karma | 3.8.0 / 6.3.4 |

Versions are taken from the inspected lockfile; dependency installation has not been independently verified.

## 🏗️ Architecture

The frontend is organized into feature-based Angular NgModules. Components manage presentation and user interactions, domain services communicate with the backend, and TypeScript interfaces describe request and response data. Shared modules provide UI and form dependencies, while custom data sources support paginated resource tables.

[![Frontend architecture](assets/diagrams/frontend-architecture.svg)](assets/diagrams/frontend-architecture.svg)

This is a conceptual source-level architecture, not a verified deployment diagram. Feature routes use `loadChildren`, although feature modules are also imported by `AppModule`; effective lazy loading has not been measured.

### Repository structure

```text
pms-frontend/
├── Dockerfile
├── Dockerfile.dev
├── nginx.conf
├── angular.json
├── karma.conf.js
├── package.json
├── package-lock.json
├── tsconfig.json
└── src/
    ├── app/
    │   ├── auth/
    │   ├── classes-groups/
    │   ├── classes-sessions/
    │   ├── common/
    │   ├── courses/
    │   ├── courses-schedules/
    │   ├── departments/
    │   ├── excuse-applications/
    │   ├── groups-students/
    │   ├── lectures/
    │   ├── navigation/
    │   ├── presences/
    │   ├── profile/
    │   ├── schools/
    │   ├── shared/
    │   ├── users/
    │   ├── welcome/
    │   ├── app-routing.module.ts
    │   ├── app.module.ts
    │   ├── core.module.ts
    │   └── material.module.ts
    ├── assets/
    ├── environments/
    ├── index.html
    ├── main.ts
    ├── styles.css
    └── test.ts
```

Selected files and directories are shown; generated cache files are omitted.

## 🔌 REST API integration

Domain services use relative paths under `/api/pms/`. The Nginx configuration removes the `/api/` prefix when forwarding requests to the backend.

| Resource | Frontend API base path |
| --- | --- |
| Authentication | `/api/pms/auth/` |
| Users and roles | `/api/pms/users/`, `/api/pms/roles/` |
| Academic organization | `/api/pms/schools/`, `/api/pms/departments/`, `/api/pms/semesters/` |
| Courses | `/api/pms/courses/`, `/api/pms/courses-schedules/` |
| Teaching organization | `/api/pms/lectures/`, `/api/pms/lecture-types/`, `/api/pms/rooms/` |
| Groups | `/api/pms/classes-groups/`, `/api/pms/groups-students/` |
| Sessions | `/api/pms/classes-sessions/` |
| Attendance | `/api/pms/presences/` |
| Absence justification | `/api/pms/excuse-applications/` |

Authentication services manage access and refresh tokens and use HTTP interceptors for bearer token attachment and error handling. The current implementation stores session data in browser localStorage. Authentication lifecycle and authorization enforcement require further review before unrestricted demonstration access.

## 🚀 Getting started

> **Safety note:** Run only in an isolated local environment with a companion backend, disposable database and synthetic data. The original stack and authentication implementation require security review before public exposure.

### Prerequisites

- A Node.js/npm combination compatible with Angular 12 and the lockfile. The production Dockerfile uses Node.js 14; the development Dockerfile uses Node.js 18. Neither is a verified or recommended modern runtime baseline.
- Network access to install npm dependencies or retrieve Docker images.
- A separately configured companion backend and isolated database for API-dependent workflows.

### Install and run locally

From the repository root:

```bash
npm ci
npm start
```

The Angular development server normally listens on `http://localhost:4200`. The snapshot does not include an Angular development API proxy, so API-dependent features require additional same-origin proxy configuration. Starting the development server alone does not start the full system.

### Configuration

| File | Purpose |
| --- | --- |
| `angular.json` | Build and serve targets, assets, styles and production budgets |
| `src/environments/environment.ts` | Development mode |
| `src/environments/environment.prod.ts` | Production mode and declared `/api` value |
| `nginx.conf` | SPA fallback and backend reverse proxy |

The production `apiUrl` property is declared but not consumed by the inspected API services; those services use hard-coded relative paths. Changing that property alone does not redirect API requests.

### Production build

```bash
npm run build -- --configuration production
```

Expected output: `dist/pms-frontend/`. The production configuration replaces the environment file and enables output hashing.

### Docker

The production Dockerfile uses a Node.js 14 build stage and an `nginx:stable-alpine` runtime stage. It serves the compiled application on container port 80.

```bash
docker build -t pms-frontend:local .
```

The container requires a network on which `spring-backend` resolves to the companion backend listening on port 8080. For example, after provisioning an isolated Docker network and backend with that hostname or alias:

```bash
docker run --rm --name pms-frontend \
  --network pms-local -p 127.0.0.1:8081:80 pms-frontend:local
```

`pms-local` is an illustrative network name, not a supplied configuration. The example binds the frontend to the local host only. The repository does not include a complete Docker Compose setup.

[![Frontend API routing](assets/diagrams/frontend-api-routing.svg)](assets/diagrams/frontend-api-routing.svg)

The existing configuration supports SPA route fallback. The build, container startup, API integration and ARM deployment were not verified during the static portfolio audit. A subsequent protected Raspberry Pi deployment was functionally verified; equivalence between the audited snapshot and deployed image remains pending. The development Dockerfile also requires compatibility and network binding review.

## 🧪 Testing

The repository includes 64 Angular TestBed component specification files using Jasmine and Karma. Most are component creation checks; dedicated authentication, business logic and end-to-end test suites are not present in the inspected snapshot.

```bash
npm test
```

A candidate non-interactive command, requiring a compatible Chrome installation, is:

```bash
npm test -- --watch=false --browsers=ChromeHeadless --code-coverage
```

Coverage reporting is configured, but no test execution or coverage measurements were performed during the portfolio audit. Some existing specifications require updates to match current components and dependencies.

## 💡 Project context and design trade-offs

- **Academic project:** The original focus was requirements analysis, design and implementation rather than production hardening.
- **Single-developer effort:** The client-side application complements the backend and reflects the technical learning involved in developing the thesis system.
- **Legacy technology stack:** Angular 12 and the original build dependencies are preserved in this snapshot. Further compatibility and vulnerability assessment is required before unrestricted demonstration access.
- **Authentication:** Custom Authentication and Token Handling and client-side role handling require further review and regression testing; the backend must enforce authorization independently.
- **Testing scope:** The existing component scaffolds provide a starting point for more comprehensive behavioral and integration tests.
- **Deployment scope:** Protected HTTPS access and functional Raspberry Pi deployment were verified during the deployment workstream. Final security and demo account acceptance remain pending; no credentials are published here.

## 🎓 Academic background and related repositories

- **Thesis:** [Presence Management System (2022)](https://estia.hua.gr/entities/publication/bf2f541a-8769-47b6-bfca-577a2e667701) — ESTIA institutional repository
- **English thesis:** [Author-approved English thesis edition (PDF)](thesis/Ioannis_Makris_Thesis_English.pdf) — includes redrawn diagrams that may differ structurally from the originals.
- **Author:** [Ioannis Makris](https://www.linkedin.com/in/ioannis-makris-fullstack-dev/)
- **Institution:** Harokopio University, School of Digital Technology, Department of Informatics and Telematics
- **Supervisor:** Anargyros Tsadimas
- **Central showcase:** [University Management System](https://github.com/john-makris/university-management-system)
- **Greek UML & ERD:** [Original academic diagrams](https://github.com/john-makris/pms-uml-diagrams/tree/main)
- **English UML & ERD:** [Author-approved English presentation edition](https://github.com/john-makris/pms-uml-diagrams/tree/english)
- **Frontend:** [pms-frontend](https://github.com/john-makris/pms-frontend)
- **Backend:** [pms-backend](https://github.com/john-makris/pms-backend)

➡️ Explore the companion [backend repository](https://github.com/john-makris/pms-backend) for server-side business logic, persistence and REST endpoints.

## 🙏 Acknowledgements & learning resources

This project was also shaped by the developer community and the educational resources I explored while learning. I would like to thank the creators who shared their knowledge and helped me develop my understanding of frontend software engineering.

<!-- Add verified learning resources here, including tutorial title, creator and what was learned. -->

## 📄 License

The original thesis is available through the [ESTIA institutional repository](https://estia.hua.gr/entities/publication/bf2f541a-8769-47b6-bfca-577a2e667701) of Harokopio University. The thesis publication permissions do not establish an open-source license for the software. No separate software license file was found in the inspected frontend snapshot.
