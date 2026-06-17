# Architecture Decision Records

An ADR records one significant decision: the situation that forced it, the choice the team made, and what the team lives with as a result. We keep them here so a new contributor can see why the project looks the way it does, and so a future change can supersede a record instead of guessing at intent.

| ADR | Decision | Status |
| :--- | :--- | :--- |
| [0001](#adr-0001-git-flow-with-develop-and-feature-branches) | Git Flow with `develop` and `feature/` branches | Accepted |
| [0002](#adr-0002-java-21-spring-boot-and-package-by-feature) | Java 21, Spring Boot, package-by-feature | Accepted |
| [0003](#adr-0003-react-vite-and-tailwind-for-the-frontend) | React, Vite, and Tailwind for the frontend | Accepted |
| [0004](#adr-0004-polyglot-persistence-influxdb-plus-postgresql) | Polyglot persistence: InfluxDB plus PostgreSQL | Accepted |
| [0005](#adr-0005-keycloak-with-hdm-ldap-federation) | Keycloak with HdM LDAP federation | Accepted |
| [0006](#adr-0006-ci-builds-images-the-server-only-pulls) | CI builds images, the server only pulls | Accepted |
| [0007](#adr-0007-test-driven-development-for-the-backend) | Test-driven development for the backend | Accepted |

---

## ADR-0001: Git Flow with `develop` and `feature/` branches

**Status:** Accepted

**Context.** Five people commit to one repository for a graded project with regular milestones. Without a shared convention, branch names and history drift, and reviewers cannot tell what a branch contains.

**Decision.** `develop` is the integration branch and the default. Every change starts as an issue, then a `feature/<slug>-#<issue>` branch off `develop`. Commits follow `<type>: <description> #<issue>`, and a CI check rejects commits that do not. `main` is protected and holds a tagged retro-state.

**Consequences.** Branch names and commits link straight to issues, so history reads as a list of decisions. The check script adds friction on malformed messages, which is the point. The full flow lives on the [Git Workflow](Git-Workflow) page.

---

## ADR-0002: Java 21, Spring Boot, and package-by-feature

**Status:** Accepted

**Context.** The backend ingests a real-time stream, stores time series, serves a REST API, and enforces auth. The team knows Java best, and the course centres on the Spring ecosystem.

**Decision.** Build the backend on Java 21 and Spring Boot 4. Organize code by feature (`receiver`, `database`, `provider`, `forecast`, `room`, `authentication`) rather than by technical layer. Program against service interfaces with separate implementations.

**Consequences.** Spring gives WebSocket/STOMP, Security, Data JPA, and validation out of the box, so the team writes domain code instead of plumbing. Feature packages keep each addition local: the forecast feature arrived without touching the receiver. The trade-off is a heavier runtime than a minimal framework would need, which Docker memory limits keep in check. See [Architecture](Architecture).

---

## ADR-0003: React, Vite, and Tailwind for the frontend

**Status:** Accepted

**Context.** The dashboard repeats similar elements (room cards, tables) and needs fast iteration during an academic term. The data updates often, so the UI has to re-render cleanly.

**Decision.** Use React for the component model, Vite for the dev server and build, Tailwind for styling, and Zustand for state.

**Consequences.** Component reuse cuts the work for repeated UI. Vite gives instant hot reload locally and a static bundle for production. Tailwind keeps styles next to markup, so there is no separate CSS to drift. The cost is a build step and the usual React learning curve for new contributors.

---

## ADR-0004: Polyglot persistence: InfluxDB plus PostgreSQL

**Status:** Accepted

**Context.** Two kinds of data live in this system. Occupancy measurements arrive continuously, are queried by time window, and never change once written. Room metadata is small, relational, and edited by hand.

**Decision.** Store occupancy and Pi metrics in InfluxDB 3, a time-series database. Store room metadata in PostgreSQL via JPA. Reuse the same PostgreSQL instance for Keycloak's own database.

**Consequences.** Each store does what it is good at: InfluxDB handles high-rate append and time-window queries, PostgreSQL handles the relational room table. Reusing one PostgreSQL container for both `occupi` and `keycloak` avoids a third data service. Two stores mean two backup and migration stories. The split is detailed on the [Data Model](Data-Model) page.

---

## ADR-0005: Keycloak with HdM LDAP federation

**Status:** Accepted

**Context.** Users are HdM students and staff who already have credentials. The app must not store passwords and must respect role-based access (admins manage rooms, everyone else reads).

**Decision.** Run Keycloak as the OAuth2 / OIDC provider with a realm that federates the HdM LDAP. The backend acts as a resource server and validates JWTs against Keycloak's JWKS. A converter maps `realm_access.roles` to Spring authorities, and room mutations require the `admin` role.

**Consequences.** Nobody manages a second password store, and the backend never sees credentials. Token validation is stateless, so the backend stays horizontally simple. Keycloak adds a container and its own config. The flow is on [Architecture](Architecture); the open hardening items (PKCE, securing the Pi's `/ws`) are on [Roadmap & Known Issues](Roadmap-and-Known-Issues).

---

## ADR-0006: CI builds images, the server only pulls

**Status:** Accepted

**Context.** The production VM is a small LXC container with no swap. An on-server Maven build once exhausted its RAM and froze the host until a reboot.

**Decision.** Build the backend and frontend images in GitHub Actions on every push to `develop`, push them to GHCR as public packages, and have the server pull them. The frontend image bakes the production URLs at build time. The server never builds.

**Consequences.** The server does light work (pull plus restart), so it stays responsive. Image builds use CI cache and run off the critical path. The cost is a registry dependency and a few minutes between merge and a ready image. A systemd timer then deploys it automatically. See [CI/CD](CI-CD) and [Deployment](Deployment).

---

## ADR-0007: Test-driven development for the backend

**Status:** Accepted

**Context.** The backend has logic that is easy to get subtly wrong: time conversion from InfluxDB, role mapping, the forecast window, security rules. Regressions in any of these are hard to spot by hand.

**Decision.** Write tests as features are built, covering the happy path, boundaries, and failure cases. Use JUnit 5 and Mockito for units, Spring Boot test slices for controllers and JPA, and Testcontainers for a real InfluxDB integration test. Skip a coverage tool by team decision and rely on per-feature test discipline plus the CI gate.

**Consequences.** A real InfluxDB integration test caught a time-type bug that unit mocks had hidden. Tests run on every backend push and block a red build. Writing tests alongside features costs time up front and saves it during refactors. The approach is detailed on the [Testing](Testing) page.
