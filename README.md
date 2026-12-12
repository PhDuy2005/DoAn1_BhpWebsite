# BHP Website — Learning & Examination Management System

**English** · [Tiếng Việt](README.vi.md)

![Java](https://img.shields.io/badge/Java-17-ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-6DB33F) ![React](https://img.shields.io/badge/React-19-149ECA) ![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1) ![gRPC](https://img.shields.io/badge/gRPC-Protobuf-087F8C) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

**A microservice-based platform for managing tutoring-center operations, online examinations and optical mark recognition (OMR) for paper-based tests.**

Developed as an academic software engineering project at the University of Information Technology, VNU-HCM. The project brings administrative workflows and student assessment into a single web application, while separating business domains into independently maintained services.

## Highlights

- **Learning operations:** student registration, student and staff records, grade and study-period management, weekly schedules, attendance, teaching resources, costs and penalties.
- **Online examinations:** question bank, reusable question groups, exam configuration, randomized question selection, answer history, submissions and scoring.
- **Paper examinations:** printable exam papers with question snapshots, scanned answer-sheet import, automatic mark recognition and per-page processing results.
- **Service integration:** REST via an API gateway; gRPC student resolution and server-streaming OMR; separate MySQL databases for management and examination.
- **Developer experience:** shared Protocol Buffer contracts, Docker Compose orchestration, aggregated API documentation and GitHub Actions CI.

## Architecture

![System architecture](docs/images/architecture.png)

The React application is served by Nginx. Browser API calls go to the gateway, which forwards requests to the appropriate Spring Boot service. Management Service issues JWTs and owns student/operational data; Exam Service handles exam rules and final scoring. Scoring Service detects marks and streams structured page results back to Exam Service. Both services access the shared exam-storage volume, while the two business services maintain separate MySQL databases.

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

**Prerequisites:** Git with access to every submodule, Docker Engine/Desktop and Docker Compose v2.

```bash
git clone --recurse-submodules https://github.com/PhDuy2005/DoAn1_BhpWebsite.git
cd DoAn1_BhpWebsite
cp .env.example .env
# PowerShell alternative: Copy-Item .env.example .env
# Edit .env before starting the stack.
docker compose up --build -d
docker compose ps
```

Open [Frontend](http://localhost:3000) or [Gateway Swagger UI](http://localhost:8084/swagger-ui.html). Database host ports are `3307` (management) and `3308` (exam); containers use port `3306` internally. The root `db-dump/` scripts initialize empty MySQL data volumes on first startup.

```bash
docker compose logs -f exam-service scoring-service
docker compose down
```

For existing clones, run `git submodule update --init --recursive`. This checks out the pinned revisions, not every remote branch tip. Do not use `docker compose down -v` unless you intend to delete local database and exam-storage volumes.

## Configuration and security

Use `.env.example` as a template. Set a fresh Base64-encoded `JWT_SECRET` shared by Management and Exam services; change the database passwords and configure SMTP only if required. The repository contains development defaults, which must not be used in production. Restrict exposed database/gRPC/Actuator ports, use HTTPS and manage secrets outside version control. Do not publish real student records, answer sheets or database exports.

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

The common GitHub Actions workflow checks Java builds/tests, Python compilation and smoke imports, frontend type checking/build, and Docker image builds. This describes the configured pipeline, not a claim that its latest execution passed.

## Additional documentation

- [Docker run guide](DOCKER.md)
- [Management business summary](Management%20Service%20(MS)%20-%20Business%20Summary.md)
- [Exam database specification](Exam%20Service%20(ES)%20-%20Database%20Schema%20Specification.md)

## Screenshots

Screenshots from the academic project report, with visible identifying details masked in selected images. These illustrate the report-time UI, not a verified capture of the latest HEAD.

| Landing page | Management dashboard |
| --- | --- |
| ![Landing page](docs/images/screenshots/landing.png) | ![Management dashboard](docs/images/screenshots/dashboard.png) |

| Timetable management | Question bank |
| --- | --- |
| ![Timetable management](docs/images/screenshots/timetable.png) | ![Question bank](docs/images/screenshots/question-bank.png) |

| Student exam details (before starting) | OMR paper-code and upload setup |
| --- | --- |
| ![Student exam details (before starting)](docs/images/screenshots/exam-detail.png) | ![OMR paper-code and upload setup](docs/images/screenshots/omr-upload.png) |


## Project context

Academic project, Faculty of Software Engineering, UIT – VNU-HCM.
<!-- Add confirmed project members, supervisor and license if appropriate. -->
