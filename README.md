# 🎟️ EventPro API — CI/CD

A Spring Boot REST API for event ticketing — organizers publish events and ticket categories, clients reserve and pay for tickets, control agents scan tickets at the door, and administrators follow reservations — packaged with a complete local CI/CD setup: a Jenkins declarative pipeline (tests, SonarQube quality gate, JaCoCo coverage, Docker image build and publish to a local registry) plus the Docker Compose stack that runs Jenkins, SonarQube, Mailpit, and that registry.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [API Endpoints](#api-endpoints)
- [CI/CD Pipeline](#cicd-pipeline)
- [Testing](#testing)
- [Performance Criteria](#performance-criteria)
- [Author](#author)
- [License](#license)

---

## <div id="overview">🎯 Overview</div>

EventPro models the full life of a paid event: an organizer creates a draft event, attaches priced ticket categories (with stock/quota), adds promotions, and publishes it; a client reserves seats (optionally with a promotion code), pays, receives tickets, and can cancel under the refund rules; a control agent scans a ticket code to check the holder in. Two scheduled jobs keep state honest in the background: unpaid reservations expire, and events that are over are completed.

This iteration of the project is the **CI/CD one**: the same API, plus the automation around it. The pipeline runs on every change Jenkins polls from SCM, executes the unit and integration test suites, enforces a SonarQube quality gate, publishes JaCoCo coverage, archives the jar, builds a Docker image tagged with the commit SHA, and pushes it (plus `latest`) to a local Docker registry. Note the honest boundary: the pipeline ends at **publishing the image** — there is no deployment stage to a server or cloud in this repository.

**Main objectives:**

- Implement the event-ticketing domain with strict state machines (event, reservation, payment, ticket, refund) and business-rule exceptions mapped to clean HTTP errors.
- Automate build quality: tests, coverage, and static analysis as pipeline gates, not manual steps.
- Produce a reproducible, versioned Docker image for every green build.
- Keep the whole toolchain (Jenkins, SonarQube, registry, mail catcher) runnable locally with one Compose file and configuration as code.

> ⚠️ This iteration has **no authentication layer**: there is no Spring Security/JWT dependency in `pom.xml`, and owner-scoped routes take the client/organizer/agent id from the URL path. Securing the API is the subject of the sibling EventPro iterations.

---

## <div id="key-features">🛠 Key Features</div>

**1. Event Management**

- Organizers create, list, and partially update (`PATCH`) their events.
- Lifecycle transitions as explicit actions: `publish`, `cancel`, `end` — guarded by an `EventStatus` state machine (`DRAFT → PUBLISHED → COMPLETED / CANCELED`).
- Public catalog: paginated list and detail of events (`GET /api/events`, `GET /api/events/{id}`).

**2. Ticket Categories & Stock**

- A shared ticket-category catalog (`GET/POST /api/ticket-categories`, find-or-create semantics, duplicate protection).
- Categories are attached to an event with price and quota; attachment, update, and removal are organizer-scoped, with in-use and stock rules enforced in the service layer.

**3. Reservations, Promotions & Payments**

- Clients reserve multiple ticket lines for an event in one request; stock and quota are checked, and a promotion code (percentage or fixed-amount discount) can be applied with usage tracking.
- Reservations are addressed by a generated reference; they can be read and cancelled by their client, with cancellation/refund rules (too-late cancellation, refund of confirmed reservations, expiry of unpaid ones).
- Payment is a two-step flow under the reservation: initiate, then confirm with an idempotency key (mismatched keys are rejected as conflicts); successful payment issues the tickets.

**4. Check-In & Dashboards**

- Control agents scan a ticket code (`POST /api/agents/{agentId}/checkin/scan`); already-used or cancelled tickets are rejected.
- Organizer sales dashboard (per-event tickets sold and revenue) and an admin dashboard listing reservations.

**5. Cross-Cutting**

- Layered architecture (controller → service → repository) with DTOs, MapStruct mappers, Bean Validation, and a global exception handler returning a uniform `ErrorResponse`.
- Scheduled jobs every 60 s: expire unpaid reservations, complete finished events.
- OpenAPI/Swagger UI via springdoc, and Spring Boot Actuator on the classpath.

**6. CI/CD & Containerization**

- Multi-stage `Dockerfile` (Temurin 25 JDK build stage → JRE-only runtime, fat jar, `EXPOSE 8080`).
- `docker-compose.yml` runs the API + PostgreSQL 18.6 with a healthcheck-gated startup and the database password as a Docker secret.
- Jenkins pipeline + `ci/` stack — see [CI/CD Pipeline](#cicd-pipeline).

---

## <div id="technologies-used">💻 Technologies Used</div>

- **Java 25** / **Spring Boot 4.1.1** (WebMVC, Data JPA, Validation, Actuator)
- **PostgreSQL** (driver 42.7.15; Compose image `postgres:18.6`) with Hibernate (`ddl-auto: update` in this iteration)
- **MapStruct 1.6.3** for entity ↔ DTO mapping, **Lombok**
- **springdoc-openapi 3.1.1** (Swagger UI / OpenAPI document)
- **Maven** (wrapper included) with Surefire (unit tests), Failsafe (integration tests), **JaCoCo 0.8.16** coverage, and the **SonarQube** Maven scanner
- **JUnit / Testcontainers** (PostgreSQL) for integration tests
- **Docker / Docker Compose** for the app stack and the CI stack
- **Jenkins** (declarative pipeline, Configuration as Code, Job DSL / pipeline plugins) + **SonarQube Community** + **Mailpit** + local **Docker Registry** (`registry:2`)

---

## <div id="project-structure">📁 Project Structure</div>

```
📦 EventPro-CI-CD
├── ci/
│   ├── docker-compose.yml        # Jenkins + SonarQube + sonar-db + Mailpit + registry
│   └── jenkins/
│       ├── Dockerfile            # Jenkins LTS + baked plugins + Docker client
│       ├── casc.yaml             # Jenkins Configuration as Code (JDK, Sonar, mail, credentials)
│       └── plugins.txt           # Pinned plugin list
├── src/
│   ├── main/
│   │   ├── java/com/eventpro/
│   │   │   ├── advice/           # GlobalExceptionHandler
│   │   │   ├── config/           # Clock, database initializer
│   │   │   ├── controller/       # REST controllers (events, tickets, transactions, users, dashboards)
│   │   │   ├── domain/           # CodeGenerator, EventDates, status/discount enums
│   │   │   ├── dto/              # Request/response DTOs
│   │   │   ├── entity/           # JPA entities (Event, Reservation, Ticket, Payment, Promotion, users…)
│   │   │   ├── exception/        # Typed business exceptions (400 / 404 / 409 / 500 families)
│   │   │   ├── mapper/           # MapStruct mappers
│   │   │   ├── repository/       # Spring Data JPA repositories
│   │   │   ├── scheduler/        # Reservation expiry + event completion jobs
│   │   │   └── service/          # Business logic
│   │   └── resources/
│   │       ├── application.yaml          # Base config (datasource, JPA, pagination)
│   │       ├── application-local.yaml    # Local profile (localhost DB, auto-create, .env import)
│   │       └── application-docker.yaml   # Docker profile (compose DB host, secrets configtree)
│   └── test/java/com/eventpro/   # Unit tests (*Test) + Testcontainers integration tests (*IT)
├── .env.example                  # Local-run environment template
├── Dockerfile                    # Multi-stage API image
├── Jenkinsfile                   # Declarative pipeline (6 stages)
├── docker-compose.yml            # API + PostgreSQL stack
├── mvnw / mvnw.cmd               # Maven wrapper
└── pom.xml
```

**Descriptions:**

- **Jenkinsfile**: the pipeline definition — test, Sonar analysis, coverage, package, Docker image, publish.
- **ci/**: everything needed to run the CI infrastructure itself locally, with Jenkins configured as code (`casc.yaml`) instead of click-ops.
- **service/**: where the business rules live (stock, quotas, promotion usability, payment idempotency, refund and check-in rules); controllers stay thin.
- **scheduler/**: `ReservationExpiryJob` and `EventCompletionJob`, both on a 60-second fixed delay.

---

## <div id="installation">📥 Installation</div>

**Requirements:**

- JDK 25 (for local Maven runs; the wrapper downloads Maven itself)
- PostgreSQL on `localhost:5432` for local runs — or Docker + Docker Compose for the containerized stack
- Docker (required for the Testcontainers integration tests and for the CI stack)

**Option A — Run locally:**

1. Clone the repository
   ```bash
   git clone "https://github.com/Sami-Regragui-Work/EventPro-CI-CD.git"
   cd EventPro-CI-CD
   ```
2. Create your `.env` from the template and set your database credentials
   ```bash
   cp .env.example .env   # DB_USERNAME, DB_PASSWORD, DB_NAME (default epa_db)
   ```
3. Start the API (the `local` profile is the default; it can auto-create the database)
   ```bash
   ./mvnw spring-boot:run
   ```

**Option B — Run with Docker Compose:**

1. Create the database password secret file expected by `docker-compose.yml` (`secrets/db.password.txt`, git-ignored; an `.example` template is provided alongside it).
2. Build and start the stack
   ```bash
   docker compose up --build
   ```

**Useful URLs (both options):**

| URL | Purpose |
| --- | --- |
| `http://localhost:8080/api/...` | REST API |
| `http://localhost:8080/swagger-ui/index.html` | Swagger UI |
| `http://localhost:8080/v3/api-docs` | OpenAPI document |

**Option C — Run the CI stack:** see [CI/CD Pipeline](#cicd-pipeline).

---

## <div id="api-endpoints">🔌 API Endpoints</div>

All routes are under `/api`. Owner ids are path parameters in this iteration (no authentication — see the note in [Overview](#overview)).

**Public events**

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/events` | List events (paginated) |
| `GET` | `/api/events/{id}` | Event detail |

**Organizer events, ticket categories & promotions**

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/organizers/{organizerId}/events` | Create event |
| `GET` | `/api/organizers/{organizerId}/events` | List my events |
| `PATCH` | `/api/organizers/{organizerId}/events/{eventId}` | Update event |
| `POST` | `/api/organizers/{organizerId}/events/{eventId}/publish` | Publish event |
| `POST` | `/api/organizers/{organizerId}/events/{eventId}/cancel` | Cancel event |
| `POST` | `/api/organizers/{organizerId}/events/{eventId}/end` | End event |
| `GET` | `/api/organizers/{organizerId}/events/{eventId}/ticket-categories` | List attached categories |
| `POST` | `/api/organizers/{organizerId}/events/{eventId}/ticket-categories` | Attach category (price + quota) |
| `PATCH` | `/api/organizers/{organizerId}/events/{eventId}/ticket-categories/{id}` | Update attached category |
| `DELETE` | `/api/organizers/{organizerId}/events/{eventId}/ticket-categories/{id}` | Remove attached category |
| `GET` | `/api/organizers/{organizerId}/events/{eventId}/promotions` | List promotions |
| `POST` | `/api/organizers/{organizerId}/events/{eventId}/promotions` | Create promotion |
| `DELETE` | `/api/organizers/{organizerId}/events/{eventId}/promotions/{id}` | Delete promotion |
| `GET` | `/api/ticket-categories` | Category catalog |
| `POST` | `/api/ticket-categories` | Find or create a category |

**Reservations & payments**

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/clients/{clientId}/events/{eventId}/reservations` | Create reservation |
| `GET` | `/api/clients/{clientId}/events/{eventId}/reservations/{reference}` | Read reservation |
| `POST` | `/api/clients/{clientId}/events/{eventId}/reservations/{reference}/cancel` | Cancel reservation |
| `POST` | `/api/clients/{clientId}/events/{eventId}/reservations/{reference}/payment` | Initiate payment |
| `POST` | `/api/clients/{clientId}/events/{eventId}/reservations/{reference}/payment/confirm` | Confirm payment (idempotency key) |
| `GET` | `/api/clients/{clientId}/events/{eventId}/reservations/{reference}/payment` | Read payment |

**Check-in, users & dashboards**

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/agents/{agentId}/checkin/scan` | Scan a ticket code |
| `GET` | `/api/users` | List users |
| `GET` | `/api/clients/{id}` | Client profile |
| `GET` | `/api/organizers/{id}` | Organizer profile |
| `GET` | `/api/organizers/{organizerId}/dashboard/sales` | Organizer sales |
| `GET` | `/api/admin/dashboard/reservations` | Admin reservation history |

---

## <div id="cicd-pipeline">🚀 CI/CD Pipeline</div>

The pipeline is defined in the `Jenkinsfile` (declarative, `agent any`, JDK tool `temurin-25`). Jenkins polls SCM every ~2 minutes (`pollSCM('H/2 * * * *')`), concurrent builds are disabled, builds time out after 30 minutes, and the last 20 builds are kept.

**Stages, in order:**

| # | Stage | What it does |
| --- | --- | --- |
| 1 | **Test (unit + integration)** | `./mvnw -B -ntp clean verify` — Surefire unit tests + Failsafe `*IT` integration tests on Testcontainers PostgreSQL |
| 2 | **Sonar analysis** | `./mvnw sonar:sonar` inside `withSonarQubeEnv('sonarqube')`, waiting for the quality gate (`sonar.qualitygate.wait=true`, 300 s timeout) — a red gate fails the build |
| 3 | **Coverage** | Publishes the JaCoCo report (`target/*.exec` against `target/classes` / `src/main/java`) in Jenkins |
| 4 | **Package** | Archives `target/*.jar` as a fingerprinted build artifact |
| 5 | **Docker image** | Builds the image tagged `localhost:5000/eventpro-api:<7-char commit SHA>` |
| 6 | **Publish image** | Pushes the SHA tag and `latest` to the local registry |

**Post actions:** JUnit results from Surefire + Failsafe are always published; on an unsuccessful build an email is sent via the Email Extension plugin (delivered to Mailpit in the local stack); the workspace is cleaned up.

**Running the CI infrastructure locally** (`ci/docker-compose.yml`, project `eventpro-ci`):

| Service | Image | Port | Role |
| --- | --- | --- | --- |
| `jenkins` | custom (`ci/jenkins/Dockerfile`, Jenkins LTS JDK 21 + plugins + Docker client) | `8081` | Pipeline controller/agent; configured by JCasC (`casc.yaml`); talks to the host Docker socket |
| `sonarqube` | `sonarqube:community` | `9000` | Static analysis + quality gate |
| `sonar-init` | `sonarqube:community` | — | One-shot: sets the Sonar admin password from its secret |
| `sonar-db` | `postgres:16-alpine` | — | SonarQube database |
| `mailpit` | `axllent/mailpit` | `8025` | Catches pipeline notification emails |
| `registry` | `registry:2` | `5000` | Local Docker registry receiving the published images |

Before starting it, create the secret files referenced by `ci/docker-compose.yml` under `secrets/` (Jenkins admin password, Sonar DB/admin passwords, Sonar token, GitHub deploy key — `.example` templates are provided; real values are git-ignored). The Jenkins container also bind-mounts a host JDK 25 (`JAVA_HOME`, default `~/.jdks/temurin-25.0.5`) as the `temurin-25` tool and needs the host Docker group id (`DOCKER_GID`) to use the mounted socket.

```bash
docker compose -f ci/docker-compose.yml up --build
# Jenkins: http://localhost:8081   SonarQube: http://localhost:9000
# Mailpit: http://localhost:8025   Registry:  http://localhost:5000
```

---

## <div id="testing">🧪 Testing</div>

```bash
./mvnw test          # unit tests only (Surefire)
./mvnw clean verify  # unit + integration tests (Failsafe; Docker required for Testcontainers)
```

The suite (37 test files) covers controllers (MockMvc slices), domain state machines, and service business rules as integration tests against a real PostgreSQL container — including reservation/payment/refund flows, ticket-category stock rules, and check-in. JaCoCo coverage is produced during `verify` and published by the pipeline.

---

## <div id="performance-criteria">⚙️ Performance Criteria</div>

- Every SCM change is built automatically: tests, SonarQube quality gate, and coverage run as pipeline gates before any image is produced.
- A green build always yields a traceable artifact: fingerprinted jar + Docker image tagged with the exact commit SHA.
- Business rules (stock, quotas, promotion validity, payment idempotency, cancellation/refund windows, ticket reuse) are enforced in the service layer and covered by integration tests.
- The runtime image ships only a JRE and the fat jar; secrets reach containers as Docker secrets, never baked into images or committed to git.
- The full toolchain (app, database, Jenkins, SonarQube, registry, mail) runs locally from Compose files, with Jenkins itself configured as code.

---

## <div id="author">👤 Author</div>

Sami Regragui
EventPro ticketing API — CI/CD iteration (Jenkins pipeline, SonarQube quality gate, JaCoCo, Docker image publishing).

---

## <div id="license">📄 License</div>

Educational and open for internal/professional/commercial adaptation with this README attached.

---

**Tech stack:** Java 25 | Spring Boot 4.1.1 | Spring Data JPA | PostgreSQL | MapStruct | springdoc-openapi | Maven | JUnit/Testcontainers | JaCoCo | Jenkins | SonarQube | Docker
**Goal:** A rule-driven event-ticketing API whose quality gates and image publishing are fully automated, end to end, on a local CI/CD stack.
