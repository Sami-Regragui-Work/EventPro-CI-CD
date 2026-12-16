# 🎟️ EventPro API — CI/CD

A Spring Boot REST API for event ticketing — organizers publish events and ticket categories, clients reserve and pay for tickets, control agents scan tickets at the door, and administrators follow reservations — packaged with a complete local CI/CD setup: a Jenkins declarative pipeline (tests, SonarQube quality gate, JaCoCo coverage, Docker image build and publish to a local registry) plus the Docker Compose stack that runs Jenkins, SonarQube, Mailpit, and that registry.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Architecture & Domain Model](#architecture)
- [Getting Started (from a clean machine)](#installation)
- [API Endpoints](#api-endpoints)
- [CI/CD Pipeline](#cicd-pipeline)
- [Testing](#testing)
- [Troubleshooting & Pitfalls](#troubleshooting)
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

## <div id="architecture">🏗 Architecture & Domain Model</div>

```
HTTP client
   │  JSON (Bean Validation on request DTOs)
   ▼
controller/   thin REST layer — routing, status codes, Pageable; no business rules
   ▼
service/      business rules + transactions: stock/quota, promotion usability,
              payment idempotency, cancellation/refund windows, check-in rules
   ▼
repository/   Spring Data JPA interfaces (derived queries + one sales projection)
   ▼
entity/       JPA entities ──► PostgreSQL (Hibernate ddl-auto: update in this iteration)

Cross-cutting: mapper/ (MapStruct entity ⇄ DTO), advice/GlobalExceptionHandler
(uniform ErrorResponse), exception/ (typed 400/404/409/500 families),
scheduler/ (60 s jobs), domain/ (code generation, date rules, enums), config/
(clock, database auto-create), springdoc OpenAPI, Actuator.
```

**Domain entities** (JPA, `users` uses `JOINED` inheritance — one row in `users` plus one row in the subclass table):

| Entity | Role / key relations |
| --- | --- |
| `User` → `Administrator`, `Organizer` (`organisationName`), `Client` (`phone`), `ControlAgent` | The four actor types; unique `email`. There is no registration endpoint in this iteration — see the SQL seeding step below |
| `Event` | Owned by an organizer; capacity, location, start/end, sales window, `EventStatus` |
| `TicketCategory` / `EventTicketCategory` | Shared category catalog; the join entity carries `unitPrice`, `totalQuantity` (stock), `maxQuotaPerClient` for one event |
| `Promotion` | Per-event discount code: `PERCENTAGE` or `FIXED_AMOUNT`, validity dates, usage limit/count |
| `Reservation` / `ReservationLine` | Client booking addressed by a generated `reference`; lines snapshot the unit price and subtotal |
| `Payment` / `Refund` | One payment per reservation (unique), idempotency key; refunds hang off the payment |
| `Ticket` | Issued per reservation line on payment confirmation; unique scan `code` |

**State machines** (enforced in services, illegal transitions → `409`):

- `EventStatus`: `DRAFT → PUBLISHED → COMPLETED / CANCELED`
- `ReservationStatus`: `PENDING_PAYMENT → CONFIRMED / EXPIRED / CANCELED / REFUNDED`
- `PaymentStatus`: `PENDING → SUCCESS / FAILED` · `RefundStatus`: `PENDING → APPROVED / REJECTED`
- `TicketStatus`: `VALID → USED / CANCELED`

**Error contract:** every failure returns the same `ErrorResponse` JSON (`timestamp`, `status`, `error`, `message`, `path`): `400` validation/bad request, `404` unknown resource, `409` state/stock/idempotency conflicts, `500` unexpected. Lists are paginated (`PageResponse`, max page size 100).

**Pinned versions worth knowing** (from `pom.xml` / Compose / Dockerfiles): Java 25, Spring Boot 4.1.1 (embedded Tomcat 11.0.29), PostgreSQL JDBC 42.7.15, MapStruct 1.6.3, springdoc-openapi 3.1.1, Hibernate Validator 9.1.5, JaCoCo 0.8.16, Sonar Maven plugin 5.9.0.7382, Maven 3.10.0 via the wrapper (wrapper 3.3.4, `only-script` — downloaded on first use), `eclipse-temurin:25-jdk`/`25-jre`, `postgres:18.6` (app DB), `postgres:16-alpine` (Sonar DB), `jenkins/jenkins:lts-jdk21` + Docker client 29.10.1, `sonarqube:community`, `registry:2`, `axllent/mailpit` (the last three are unpinned upstream tags).

---

## <div id="installation">📥 Getting Started (from a clean machine)</div>

Everything below uses placeholders (`<...>`) — substitute your own values. Real `.env` and `secrets/*` files are git-ignored; only the `*.example*` templates are committed. Never commit a filled-in copy.

### Prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| JDK | **25** (Temurin recommended) — check `java -version` | Local Maven runs; also bind-mounted into Jenkins for the CI stack |
| Maven | none — `./mvnw` downloads Maven **3.10.0** on first use (needs network) | Build/test/run |
| Git | any recent | Clone; Jenkins SCM polling |
| PostgreSQL | **18.6** to match Compose (any recent 16+ works locally) on `localhost:5432` | Option A only |
| Docker Engine + Compose v2 | recent — check `docker compose version` | Option B, Testcontainers tests, CI stack |
| `curl` (+ `jq` optional) | any | Verification steps below |

Ports used across the whole project (make sure they are free): `8080` API, `5432` local PostgreSQL, `8081` Jenkins, `9000` SonarQube, `8025` Mailpit UI, `5000` Docker registry. The CI stack (Jenkins + SonarQube) wants roughly 4 GB of free RAM.

### Option A — Run locally (JDK + your PostgreSQL)

1. Clone:
   ```bash
   git clone "https://github.com/Sami-Regragui-Work/EventPro-CI-CD.git"
   cd EventPro-CI-CD
   ```
2. Make sure PostgreSQL is running and you know a login that can create databases. Either reuse the default `postgres` superuser, or create a dedicated user (placeholders — run as a PostgreSQL superuser):
   ```sql
   CREATE USER <db_user> WITH PASSWORD '<choose-a-db-password>' CREATEDB;
   -- No CREATE DATABASE needed: the local profile auto-creates it (step 4).
   -- If you prefer to pre-create it (then CREATEDB is unnecessary):
   CREATE DATABASE epa_db OWNER <db_user>;
   ```
   No local PostgreSQL? Run just the database in Docker and keep the app on the JDK:
   ```bash
   docker run -d --name eventpro-db -p 5432:5432 \
     -e POSTGRES_DB=epa_db -e POSTGRES_PASSWORD='<choose-a-db-password>' postgres:18.6
   ```
3. Create `.env` from the template and fill it in (`.env.example` documents the same keys):
   ```bash
   cp .env.example .env
   ```
   ```dotenv
   DB_USERNAME=<db_user>            # default in the template: postgres
   DB_PASSWORD=<choose-a-db-password>
   DB_NAME=epa_db                   # letters/digits/underscore only (validated at startup)
   ```
   The `local` profile (the default) imports `.env` as properties; exporting the same variables in your shell works too.
4. Start the API:
   ```bash
   ./mvnw spring-boot:run
   # or build a jar: ./mvnw -DskipTests package
   #                 java -jar target/eventpro_api-0.0.1-SNAPSHOT.jar
   ```
   On first start the `local` profile connects to the `postgres` maintenance database and creates `epa_db` if it is missing (`app.database.auto-create=true`, local only), then Hibernate creates/updates the schema (`ddl-auto: update`). Wait for `Started EventproApiApplication` in the log. Stop with `Ctrl+C`.

### Option B — Run the app stack with Docker Compose (no local JDK/PostgreSQL)

1. Clone as above, then create the one secret file the app stack needs. Write it **without a trailing newline** (`printf`, not `echo`) and lock down permissions:
   ```bash
   printf '%s' '<choose-a-db-password>' > secrets/db.password.txt
   chmod 600 secrets/db.password.txt
   ```
   This single file feeds both sides: PostgreSQL reads it via `POSTGRES_PASSWORD_FILE`, and the API receives it as the Docker secret `spring.datasource.password` (Spring configtree import in the `docker` profile). No `.env` is read in this mode.
2. Build and start (first build downloads Maven + dependencies inside the image; needs network):
   ```bash
   docker compose up --build        # add -d to detach; then: docker compose logs -f api
   ```
   Compose starts `postgres:18.6` first, waits for its `pg_isready` healthcheck, then starts the API (`eventpro-api:dev`, profile `docker`, DB host `postgres`). The database name/user are fixed in `docker-compose.yml` (`epa_db` / `postgres`); data persists in the `pgdata` volume. Note the database port is **not** published to the host in this stack — reach it with `docker compose exec postgres psql -U postgres -d epa_db`.
3. Stop with `docker compose down` (keeps data) or `docker compose down -v` (⚠️ deletes the database volume).

### First data: seed the actors (required — there is no registration endpoint)

This iteration has no sign-up route and no seeded accounts, and owner-scoped URLs need existing organizer/client/agent ids. After the first successful start (schema created), insert one of each actor. `users` is the parent table (`JOINED` inheritance), so each actor is two inserts sharing the generated id:

```bash
# Option A (local PostgreSQL):   psql -h localhost -U <db_user> -d epa_db
# Option B (Compose):            docker compose exec postgres psql -U postgres -d epa_db
```

```sql
WITH u AS (INSERT INTO users (name, email) VALUES ('Demo Organizer', 'organizer@example.com') RETURNING id)
INSERT INTO organizers (id, organisation_name) SELECT id, 'Demo Org' FROM u RETURNING id;   -- note the organizer id

WITH u AS (INSERT INTO users (name, email) VALUES ('Demo Client', 'client@example.com') RETURNING id)
INSERT INTO clients (id, phone) SELECT id, NULL FROM u RETURNING id;                          -- note the client id

WITH u AS (INSERT INTO users (name, email) VALUES ('Demo Agent', 'agent@example.com') RETURNING id)
INSERT INTO control_agents (id) SELECT id FROM u RETURNING id;                                 -- note the agent id

WITH u AS (INSERT INTO users (name, email) VALUES ('Demo Admin', 'admin@example.com') RETURNING id)
INSERT INTO administrators (id) SELECT id FROM u RETURNING id;
```

No restart is needed after seeding. `GET http://localhost:8080/api/users` confirms the four actors exist.

### Verify it runs (smoke test, end to end)

```bash
export BASE=http://localhost:8080
export ORG_ID=<organizer-id-from-seeding> CLIENT_ID=<client-id-from-seeding>

curl -s $BASE/actuator/health                 # {"status":"UP"}
curl -s "$BASE/api/events"                    # paginated catalog (empty at first)

# Organizer creates an event -> 201, keep its "id"
curl -s -X POST $BASE/api/organizers/$ORG_ID/events -H 'Content-Type: application/json' -d '{
  "title":"Demo concert","location":"Main hall","capacity":100,
  "startDate":"2030-06-01T18:00:00Z","salesOpeningDate":"2020-01-01T00:00:00Z",
  "salesClosingDate":"2030-05-31T18:00:00Z"}'
export EVENT_ID=<id-from-response>

# Attach a priced ticket category -> 201, keep its "id", then publish the event
curl -s -X POST $BASE/api/organizers/$ORG_ID/events/$EVENT_ID/ticket-categories \
  -H 'Content-Type: application/json' \
  -d '{"name":"Standard","unitPrice":50.00,"totalQuantity":100,"maxQuotaPerClient":4}'
export CATEGORY_ID=<id-from-response>
curl -s -o /dev/null -w '%{http_code}\n' -X POST $BASE/api/organizers/$ORG_ID/events/$EVENT_ID/publish   # 200

# Client reserves one ticket -> 201, keep the reservation "reference"
curl -s -X POST $BASE/api/clients/$CLIENT_ID/events/$EVENT_ID/reservations \
  -H 'Content-Type: application/json' \
  -d "{\"reservationLines\":[{\"eventTicketCategoryId\":$CATEGORY_ID,\"quantity\":1}]}"
export REFERENCE=<reference-from-response>

# Two-step payment: initiate returns an idempotencyKey; confirm with it issues the ticket(s)
curl -s -X POST $BASE/api/clients/$CLIENT_ID/events/$EVENT_ID/reservations/$REFERENCE/payment
curl -s -X POST $BASE/api/clients/$CLIENT_ID/events/$EVENT_ID/reservations/$REFERENCE/payment/confirm \
  -H 'Content-Type: application/json' -d '{"idempotencyKey":"<key-from-initiate-response>"}'
```

**Useful URLs (both options):**

| URL | Purpose |
| --- | --- |
| `http://localhost:8080/api/...` | REST API |
| `http://localhost:8080/swagger-ui/index.html` | Swagger UI (try every endpoint from the browser) |
| `http://localhost:8080/v3/api-docs` | OpenAPI document |
| `http://localhost:8080/actuator/health` | Health check |

**Configuration reference** (`src/main/resources/application*.yaml`): profiles are `local` (default; `.env` import, DB host `localhost`, auto-create on) and `docker` (configtree secrets, DB host `postgres`, auto-create off). Overridable values: `DB_USERNAME` / `DB_PASSWORD` / `DB_NAME`, `app.database.host` / `app.database.port` (point these at any reachable PostgreSQL, e.g. a managed instance), `SPRING_PROFILES_ACTIVE`, and `server.port` if `8080` is taken (`--server.port=8082`).

**Option C — Run the CI stack (Jenkins/SonarQube/registry/Mailpit):** full step-by-step in [CI/CD Pipeline](#cicd-pipeline) below.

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

### Running the CI infrastructure locally

`ci/docker-compose.yml` (Compose project `eventpro-ci`) runs the whole toolchain; Jenkins is configured as code (`ci/jenkins/casc.yaml`, mounted read-only) — there is no setup wizard and no click-ops for users, credentials, the JDK tool, Sonar, or mail.

| Service | Image | Host port | Role |
| --- | --- | --- | --- |
| `jenkins` | custom (`ci/jenkins/Dockerfile`: Jenkins LTS on JDK 21, 18 pinned plugins from `plugins.txt`, Docker client 29.10.1) | `8081` (`JENKINS_HTTP_PORT`) | Pipeline controller/agent (2 executors); builds run with the bind-mounted host JDK 25 (`temurin-25` tool); talks to the host Docker daemon via the mounted socket |
| `sonarqube` | `sonarqube:community` | `9000` (`SONAR_HTTP_PORT`) | Static analysis + quality gate; project key `eventpro-api` (from `pom.xml`) |
| `sonar-init` | `sonarqube:community` | — | One-shot: waits for Sonar to be UP, then changes the factory admin password to your secret (idempotent) |
| `sonar-db` | `postgres:16-alpine` | — (internal only) | SonarQube database `sonarqube_db`, user `sonarqube` |
| `mailpit` | `axllent/mailpit` | `8025` (UI); SMTP `1025` internal only | Catches pipeline notification emails (no auth/TLS; Jenkins mailer + email-ext are pre-pointed at `mailpit:1025` in `casc.yaml`) |
| `registry` | `registry:2` | `5000` | Local Docker registry receiving the published images (`eventpro-api:<sha>` + `latest`) |

**Step 1 — Host pre-configuration.**

- A **JDK 25 directory on the host** is bind-mounted into Jenkins at `/opt/jdk-25`. Compose defaults to `~/.jdks/temurin-25.0.5` and refuses to create the path (`create_host_path: false`), so either install Temurin 25 there or point `JAVA_HOME` at your JDK 25 home when starting the stack. Verify with `<jdk25-home>/bin/java -version`.
- Jenkins needs the host **Docker group id** to use the mounted `/var/run/docker.sock` (default `986`): `getent group docker | cut -d: -f3` — pass it as `DOCKER_GID` if it differs. ⚠️ Socket access is effectively host-root; this stack is for local/trusted use only.
- On Linux, SonarQube's embedded search engine typically needs `vm.max_map_count >= 262144` on the host: check `sysctl vm.max_map_count`, raise it if Sonar exits with a bootstrap error (`sudo sysctl -w vm.max_map_count=262144`, persist in `/etc/sysctl.conf`).
- Free ports `8081`, `9000`, `8025`, `5000` (or override `JENKINS_HTTP_PORT` / `SONAR_HTTP_PORT`).

**Step 2 — Create the secret files** (all under `secrets/`, git-ignored, `.example` templates alongside; write values with `printf '%s'` — no trailing newline — then `chmod 600`):

| File | What it is | How to produce it |
| --- | --- | --- |
| `secrets/jenkins.password.txt` | Jenkins admin password (user id from `JENKINS_ADMIN_ID`, default `admin`) | `printf '%s' '<choose-a-jenkins-password>' > secrets/jenkins.password.txt` |
| `secrets/sonar.db.password.txt` | Password of Sonar's PostgreSQL user | `printf '%s' '<choose-a-sonar-db-password>' > secrets/sonar.db.password.txt` |
| `secrets/sonar.admin.password.txt` | SonarQube `admin` password (applied by `sonar-init` on first boot) | `printf '%s' '<choose-a-sonar-admin-password>' > secrets/sonar.admin.password.txt` |
| `secrets/sonar.token.txt` | Sonar analysis token Jenkins uses (credential id `sonar-token`) | Chicken-and-egg: create a placeholder now, replace it in Step 4 — `printf '%s' 'placeholder-replace-me' > secrets/sonar.token.txt` |
| `secrets/github_deploy_key` | SSH private key Jenkins uses to clone the repo (credential id `github-deploy-key`, user `git`) | `ssh-keygen -t ed25519 -f secrets/github_deploy_key -N ''`, then add `secrets/github_deploy_key.pub` as a **read-only deploy key** on the GitHub repo. Required as a file even if you clone over HTTPS — Compose/JCasC declare it unconditionally |
| `secrets/db.password.txt` | App database password (only for the app stack, Option B above) | See Option B |

**Step 3 — Start the stack** (first start pulls/builds images and SonarQube takes a few minutes to become healthy; its healthcheck allows a 120 s start period):

```bash
JAVA_HOME=<path-to-jdk-25> DOCKER_GID=<docker-group-id> \
  docker compose -f ci/docker-compose.yml up --build -d
docker compose -f ci/docker-compose.yml ps        # wait until sonarqube is (healthy), sonar-init exited 0
docker compose -f ci/docker-compose.yml logs -f jenkins sonarqube sonar-init
```

URLs: Jenkins `http://localhost:8081` · SonarQube `http://localhost:9000` · Mailpit `http://localhost:8025` · Registry `http://localhost:5000`.

**Step 4 — SonarQube first login + analysis token.**

1. Open `http://localhost:9000`, log in as `admin` with the password from `secrets/sonar.admin.password.txt` (already applied by `sonar-init` — the factory default no longer works).
2. Generate a token: avatar → **My Account → Security → Generate Token** (a user token is fine locally; global analysis tokens also work). Copy it once — Sonar won't show it again.
3. Store it and recreate Jenkins so JCasC reloads the `sonar-token` credential from the updated secret file:
   ```bash
   printf '%s' '<paste-sonar-token>' > secrets/sonar.token.txt
   chmod 600 secrets/sonar.token.txt
   docker compose -f ci/docker-compose.yml up -d --force-recreate jenkins
   ```
4. The `eventpro-api` project and its quality gate are created by the first analysis; until then there is nothing to configure in Sonar. The pipeline waits on the gate (`sonar.qualitygate.wait=true`, 300 s) — check **Administration → Quality Gates** if you want stricter/looser conditions than the built-in default.

**Step 5 — Create the Jenkins job** (JCasC configures the controller, but deliberately no job — you create it once):

1. Open `http://localhost:8081`, log in as `admin` (or your `JENKINS_ADMIN_ID`) with `secrets/jenkins.password.txt`. No setup wizard, no plugin selection — everything is baked in.
2. **New Item → Pipeline**, name it e.g. `eventpro-api`.
3. Under **Pipeline**: Definition = *Pipeline script from SCM*; SCM = *Git*; Repository URL = your clone URL — SSH form (`git@github.com:<owner>/<repo>.git`) with Credentials = `github-deploy-key`, or the HTTPS URL with no credentials for a public repo; Branch = the branch containing the `Jenkinsfile` (e.g. `*/main`); Script Path = `Jenkinsfile`.
4. Save, then **Build Now** once. This first run registers the `pollSCM('H/2 * * * *')` trigger from the `Jenkinsfile`; afterwards Jenkins polls the repo roughly every 2 minutes and builds new commits automatically (concurrent builds disabled, 30 min timeout, last 20 builds kept).

**Step 6 — Verify the pipeline outputs.**

```bash
curl -s http://localhost:5000/v2/_catalog                          # {"repositories":["eventpro-api"]}
curl -s http://localhost:5000/v2/eventpro-api/tags/list            # <7-char-sha> and latest
curl -s http://localhost:9000/api/system/status                    # {"status":"UP",...}
docker pull localhost:5000/eventpro-api:latest                     # the published image (needs the app DB + secret to actually run)
```

In Jenkins, a green build shows the stage view, JUnit results (Surefire + Failsafe), the JaCoCo coverage trend, and the archived fingerprinted jar; the build description is the published image reference. Force a red build (e.g. break a test on a scratch branch) to see the failure email land in Mailpit at `http://localhost:8025` (addressed to `dev@eventpro.local`).

**Stop / reset:** `docker compose -f ci/docker-compose.yml down` keeps all volumes (`jenkins_home`, Sonar data/db, registry). `down -v` ⚠️ wipes them — Jenkins job, Sonar history/token, and published images are gone, and Steps 4–5 must be redone.

---

## <div id="testing">🧪 Testing</div>

```bash
./mvnw test                                   # unit tests only (Surefire, *Test) — no Docker needed
./mvnw -Dtest=<TestClassName> test            # a single unit test class
./mvnw clean verify                           # unit + integration tests (Failsafe, *IT)
./mvnw -Dit.test=<ITClassName> verify         # a single integration test class
./mvnw -DskipTests package                    # build the jar only: target/eventpro_api-0.0.1-SNAPSHOT.jar
```

Integration tests use **Testcontainers**: Docker must be running and reachable, and the first run pulls the PostgreSQL test image (random host ports, throwaway containers — your dev database and `.env` are not touched, and database auto-create is disabled for tests in `pom.xml`). The suite (37 test files) covers controllers (MockMvc slices), domain state machines, and service business rules as integration tests against a real PostgreSQL container — including reservation/payment/refund flows, ticket-category stock rules, and check-in.

Reports after a run: Surefire `target/surefire-reports/`, Failsafe `target/failsafe-reports/`, JaCoCo HTML/XML at `target/site/jacoco/` (unit) and `target/site/jacoco-it/` (integration). To run Sonar analysis by hand against the local CI stack (the pipeline normally does this):

```bash
./mvnw clean verify sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<sonar-token>          # placeholder — the token from CI Step 4; never commit it
# project key/name (eventpro-api / EventPro API) and JaCoCo/JUnit report paths come from pom.xml
```

---

## <div id="troubleshooting">🧯 Troubleshooting & Pitfalls</div>

**App won't start / can't connect to the database (local run).** PostgreSQL must be up on `localhost:5432` *before* the app, and the `local` profile auto-creates `epa_db` only if the `.env` user may connect to the `postgres` maintenance database and holds `CREATEDB` (or the database already exists). `DB_NAME` must match `[A-Za-z_][A-Za-z0-9_]*` — anything else is rejected at startup. Check `DB_USERNAME`/`DB_PASSWORD` in `.env` actually match the PostgreSQL login (test with `psql -h localhost -U <db_user> -d postgres`).

**Changed `secrets/db.password.txt` and now the Compose stack can't log in.** PostgreSQL only applies `POSTGRES_PASSWORD_FILE` when the `pgdata` volume is first initialized; afterwards the stored password wins and the API (reading the new file) fails authentication. Either set the file back to the original value, change the password inside PostgreSQL (`ALTER USER postgres PASSWORD '<new-password>'` via `docker compose exec postgres psql -U postgres`), or reset with `docker compose down -v` (⚠️ deletes all app data). The same first-init rule applies to `sonar.db.password.txt` / the `sonar_db_data` volume in the CI stack.

**Secret file has a trailing newline.** Always write secret files with `printf '%s'` (or `tr -d '\n'`), not `echo` — a stray newline becomes part of the password/token and produces baffling auth failures. Also `chmod 600` them; they are git-ignored, but keep them that way.

**Port already in use.** `8080` (app), `5432` (local PostgreSQL), `8081`/`9000`/`8025`/`5000` (CI stack). Override with `--server.port=<port>`, `JENKINS_HTTP_PORT`, or `SONAR_HTTP_PORT` — but note `casc.yaml` hard-codes the Jenkins URL as `http://localhost:8081/`, so build/email links assume the default port.

**Empty catalog / `404` on organizer routes.** Expected on a fresh database: there is no registration endpoint and nothing is seeded in this iteration. Run the actor-seeding SQL in [Getting Started](#installation) and use the returned ids in the URLs. This iteration has **no authentication** — ids in the path are the only scoping, so don't expose it beyond local development.

**CI stack: Jenkins container fails to start / JDK tool missing.** The host JDK 25 bind mount uses `create_host_path: false`: if `JAVA_HOME` (default `~/.jdks/temurin-25.0.5`) doesn't exist, Compose errors out instead of creating an empty directory. Point `JAVA_HOME` at a real JDK 25 home. Pipeline `docker` steps failing with socket permission errors mean `DOCKER_GID` doesn't match the host `docker` group.

**CI stack: SonarQube exits or never becomes healthy.** Usually the host `vm.max_map_count` (needs ≥ 262144 on Linux) or not enough RAM — check `docker compose -f ci/docker-compose.yml logs sonarqube`. First boot legitimately takes a few minutes. If `sonar-init` logs that neither the default nor the configured admin password works, the `sonar.admin.password.txt` was changed after the Sonar volume was initialized: log in with the old password and change it in the UI, or reset the CI volumes (`down -v`, ⚠️ loses Sonar history and the token).

**Pipeline fails at Sonar analysis with `401`/unauthorized.** `secrets/sonar.token.txt` still contains the placeholder, or the token was revoked. Generate a fresh token in Sonar (Step 4), rewrite the file, and recreate Jenkins (`up -d --force-recreate jenkins`) so JCasC reloads the credential — editing the file alone does not update the running controller.

**Pipeline doesn't trigger on push.** There is no webhook — Jenkins *polls* SCM every ~2 minutes, and the trigger only exists after the job's first manual **Build Now** (the `Jenkinsfile` registers it). Also confirm the job's branch spec matches the branch you push to, and that the `github-deploy-key` public half is installed as a read-only deploy key if you clone over SSH.

**Registry push/pull issues.** `localhost:5000` works without TLS because Docker treats loopback registries as secure; from inside the Jenkins container the Docker client talks to the *host* daemon, so `localhost:5000` still resolves to the published registry port. If you rename the registry host, the pipeline's `REGISTRY` env in the `Jenkinsfile` must change too.

**Tests hang or fail to start containers.** Testcontainers needs a reachable Docker daemon (`docker info` should succeed as your user); the first `verify` also pulls images and downloads Maven/dependencies, so it is slow and needs network. Unit tests (`./mvnw test`) need neither Docker nor a database.

**First build is slow / needs network.** The Maven wrapper, dependencies, Docker base images, and Jenkins plugins are all downloaded on first use (plugins are baked into the Jenkins image at build time). Subsequent builds reuse the caches/volumes.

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
