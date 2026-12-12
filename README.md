# BHP Website — Learning & Examination Management System

**English** · [Tiếng Việt](README.vi.md)

![Java](https://img.shields.io/badge/Java-17-ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F) ![React](https://img.shields.io/badge/React-19-149ECA) ![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1) ![gRPC](https://img.shields.io/badge/gRPC-Protobuf-087F8C) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

**A microservice-based platform for managing tutoring-center operations, online examinations and optical mark recognition (OMR) for paper-based tests.**

Developed as an academic software engineering project at the University of Information Technology, VNU-HCM. The project brings administrative workflows and student assessment into a single web application, while separating business domains into independently maintained services.

![BHP Website landing page from the project report](docs/images/screenshots/landing.png)

## Contents

- [Highlights](#highlights) · [Screenshots](#screenshots)
- [Architecture](#architecture) · [Engineering decisions](#engineering-decisions) · [Key workflows](#key-workflows)
- [Repositories](#repositories) · [Technology stack](#technology-stack)
- [Quick start](#quick-start) · [Configuration and security](#configuration-and-security)
- [API and service contracts](#api-and-service-contracts) · [Quality and CI](#quality-and-ci)
- [Additional documentation](#additional-documentation) · [Project context](#project-context)

## Highlights

- **Learning operations:** student registration, student and staff records, grade and study-period management, weekly schedules, attendance, teaching resources, costs and penalties.
- **Online examinations:** question bank, reusable question groups, exam configuration, randomized question selection, answer history, submissions and scoring.
- **Paper examinations:** printable exam papers with question snapshots, scanned answer-sheet import, automatic mark recognition and per-page processing results.
- **Service integration:** REST via an API gateway; gRPC student resolution and server-streaming OMR; separate MySQL databases for management and examination.
- **Developer experience:** shared Protocol Buffer contracts, Docker Compose orchestration, aggregated API documentation and GitHub Actions CI.

## Architecture

![System architecture](docs/images/architecture.png)

The React application is served by Nginx. Browser API calls go to the gateway, which forwards requests to the appropriate Spring Boot service. Management Service issues JWTs and owns student/operational data; Exam Service handles exam rules and final scoring. Scoring Service detects marks and streams structured page results back to Exam Service. Both services access the shared exam-storage volume, while the two business services maintain separate MySQL databases.

## Engineering decisions

| Problem | Implementation and benefit | Trade-off |
| --- | --- | --- |
| Separate learning operations from examination | Management and Exam own separate schemas in separate MySQL instances in Compose. The Gateway gives browser clients one REST entry point, and Exam resolves student identifiers through Management gRPC. | Cross-service workflows depend on service availability and timeouts. The Gateway routes requests and handles CORS. Authorization stays with downstream services. |
| Process scanned PDFs without holding the upload request open | Exam creates an asynchronous job and receives page results from Scoring over a server-streaming RPC. Exam maps recognized marks to the paper snapshot and owns final scoring. | Clients poll for progress. Each page can fail independently, and shared storage couples the two services to a common mount. |
| Preserve the questions a student received | Exam snapshots selected questions for attempts and generated papers. This lets scoring use the version attached to the attempt or paper. | Snapshots duplicate data and require a policy for correcting questions after an attempt starts or a paper is generated. |
| Coordinate builds across separate repositories | The integration repository stores shared Protobuf contracts and pins each component through a gitlink. This makes the set of source revisions explicit. | A component merge requires a follow-up gitlink update to enter the integrated stack. Standalone builds may still need the integration checkout for the shared contracts. |

## Repositories

| Component | Repository | Submodule path | Default port |
| --- | --- | --- | --- |
| Frontend | [Project_1](https://github.com/TuantdUIT/Project_1/tree/APIGateway_implement) | `Project_1` | `3000` |
| API Gateway | [BhpWebsite_ApiGateway](https://github.com/PhDuy2005/BhpWebsite_ApiGateway/tree/main) | `APIGateway/ApiGateway` | `8084` |
| Management Service | [ManagementService_BhpWebbsite](https://github.com/PhDuy2005/ManagementService_BhpWebbsite/tree/main) | `ManagementService` | `8081 / 9092 (gRPC)` |
| Exam Service | [ExamService](https://github.com/PhDuy2005/ExamService/tree/main) | `ExamService/ExamService` | `8080` |
| Scoring Service | [BhpWebsite_ScoringService](https://github.com/PhDuy2005/BhpWebsite_ScoringService/tree/main) | `ScoringService` | `50051 (gRPC)` |

Frontend is maintained on the `APIGateway_implement` branch. This repository orchestrates the services and stores their shared contracts; its Git submodules pin reproducible revisions.

## Key workflows

### Online examination

![Online exam lifecycle](docs/images/online-exam.png)

The exam is configured and published. When an eligible student starts an attempt, questions are selected and snapshotted. Answer changes are persisted; the final submission uses the configured scoring rules for MCQ, TFQ and SAQ questions.

### OMR paper examination

![OMR workflow](docs/images/omr-workflow.png)

[Open the full-size OMR diagram](docs/images/omr-workflow.svg)

A scanned PDF is uploaded to Exam Service, which creates a job and returns HTTP 202. An asynchronous worker calls `ReadOmr` on Scoring Service. Each streamed page carries detected student/paper codes, section answers or an error. Exam Service resolves the student through Management Service, maps answers to the exam-paper snapshot, applies scoring rules and persists page results. Clients can poll the job endpoint for progress and results.

### OMR recognition example

| Before recognition — scanned answer sheet | After recognition — detected marks |
| --- | --- |
| ![Original scanned answer sheet with personal identifiers masked](docs/images/omr/answer-sheet-before.png) | ![OMR output showing highlighted detected bubbles](docs/images/omr/answer-sheet-after.png) |

The actual recognition output highlights detected bubbles in the paper code and all three answer sections: multiple choice (MCQ), true/false (TFQ) and short answer (SAQ). The overlay visualizes detected marks, not correctness or the final score. The candidate name and identification number have been masked in both images for publication. This is an illustrative sample, not an accuracy benchmark.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Ant Design, TanStack Query, Nginx |
| Backend | Java 17, Spring Boot 4, Spring MVC, Spring Security, Spring Data JPA, Gradle |
| API integration | Spring Cloud Gateway MVC, REST, OpenAPI, gRPC, Protocol Buffers |
| OMR | Python 3.12 (CI), OpenCV, NumPy, PyMuPDF, FastAPI, grpcio |
| Data & deployment | MySQL 8.4, Docker Compose, named volumes, GitHub Actions |

## Quick start

Install Git, Docker Engine or Docker Desktop, and Docker Compose v2. A credential-free recursive clone of the documented revision succeeded with all five submodules. If a component becomes private, Git must have read access to its pinned revision.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# PowerShell alternative: Copy-Item .env.example .env
git submodule status --recursive
```

Set `JWT_SECRET` and both database passwords in `.env`. Follow the [Docker run guide](DOCKER.md) to start with isolated databases, check readiness, access the [frontend](http://localhost:3000) and [Gateway Swagger UI](http://localhost:8084/swagger-ui.html), and stop the stack. The default Compose file imports the tracked SQL dumps on first startup. Use the guide's empty-database override for a public portfolio or when the data provenance is unconfirmed.

For existing clones, run `git submodule update --init --recursive` to check out the pinned revisions. Use component READMEs for native tooling and standalone prerequisites.

## Configuration and security

The Compose stack uses development defaults, including published service ports, root database users, broad Management Actuator exposure and diagnostic logging. For any public environment, use TLS, restrict CORS and network exposure, use least-privilege database users, limit Actuator exposure and keep secrets and SMTP credentials outside Git. Review database dumps, answer sheets and diagnostic images for personal data before sharing them.

```bash
openssl rand -base64 64
```

Use the generated value as the shared `JWT_SECRET` for Management and Exam. Keep `GEMINI_API_KEY` empty. Vite can substitute it into browser code if referenced, and the Compose frontend build passes only the two public API URL variables. For native frontend development, Vite reads the `.env` in the parent directory of `Project_1`.

The Gateway's multipart limits are 100 MB per file and 110 MB per request. Management and Exam each default to 50 MB per file and per request, so downstream services enforce the tighter ceiling, including multipart overhead. Gateway rate-limit settings are present, but no enforcement was identified at the documented revision.

## API and service contracts

- Gateway Swagger UI: `http://localhost:8084/swagger-ui.html`
- Management OpenAPI: `/docs/management-service/v3/api-docs`
- Exam OpenAPI: `/docs/exam-service/v3/api-docs`
- Student resolver: [`proto/management/v1/student_resolver.proto`](proto/management/v1/student_resolver.proto)
- OMR stream: [`proto/scoring/v1/scoring_normal.proto`](proto/scoring/v1/scoring_normal.proto)

## Repository layout

```text
DoAn1_BhpWebsite/
├── APIGateway/ApiGateway/     # Gateway submodule
├── ManagementService/        # Management submodule
├── ExamService/ExamService/   # Examination submodule
├── ScoringService/           # OMR submodule
├── Project_1/                # Frontend submodule
├── proto/                    # Shared gRPC contracts
├── db-dump/                  # Database initialization
├── .github/workflows/        # Integrated CI
├── .env.example
└── docker-compose.yml
```

## Quality and CI

The Common CI workflow defines Java builds and tests, Python compile and smoke checks, frontend type checking and build, and Docker builds. [Run #10](https://github.com/PhDuy2005/DoAn1_BhpWebsite/actions/runs/48916606229) failed while fetching the integration repository during checkout. Build and test steps did not run. See the [verification report](docs/reviews/readme-improvement-report.md) for local checks and remaining gates.

The recognition example above illustrates the OMR output. The [evaluation plan](docs/omr-evaluation.md) defines how to measure accuracy, processing time and failed-page rate on a labeled synthetic dataset.

## Additional documentation

- [Docker run guide](DOCKER.md)
- [Management business summary](Management%20Service%20(MS)%20-%20Business%20Summary.md)
- [Management database design](%F0%9F%93%98%20Management%20Service%20Database%20Design%20(Final%20Version).md)
- [Exam database specification](Exam%20Service%20(ES)%20-%20Database%20Schema%20Specification.md)
- [Frontend development notes](https://github.com/TuantdUIT/Project_1/tree/APIGateway_implement)
- [Repository layout](#repository-layout) · [API and service contracts](#api-and-service-contracts) · [Troubleshooting](DOCKER.md#troubleshooting)

## Screenshots

Screenshots from the academic project report, with visible identifying details masked in selected images. These illustrate the report-time UI, not a verified capture of the latest HEAD.

![Management dashboard from the project report](docs/images/screenshots/dashboard.png)

| Timetable management | Question bank |
| --- | --- |
| ![Timetable management](docs/images/screenshots/timetable.png) | ![Question bank](docs/images/screenshots/question-bank.png) |

| Student exam details (before starting) | OMR paper-code and upload setup |
| --- | --- |
| ![Student exam details (before starting)](docs/images/screenshots/exam-detail.png) | ![OMR paper-code and upload setup](docs/images/screenshots/omr-upload.png) |


## Project context

Academic project, Faculty of Software Engineering, UIT – VNU-HCM. The integration repository has no published license file. Individual contribution attributions are pending team confirmation.
