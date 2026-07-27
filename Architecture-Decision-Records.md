# Architecture Decision Records

An ADR records one significant decision: the situation that forced it, the choice the team made, and what the team lives with as a result. We keep them so a new contributor can see why the project looks the way it does, and so a future change can supersede a record instead of guessing at intent.

The numbered records live in the repository at [`docs/adr/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/docs/adr) and are written in German. This page summarizes them in English and adds the foundational stack decisions the team made before the ADR directory existed. Where the two disagree, the files in `docs/adr/` win.

Two shorter decision logs sit next to the code they concern: [`backend/docs/decisions.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/backend/docs/decisions.md) for backend-internal choices such as the package cut, and [`raspberry/docs/decisions.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/raspberry/docs/decisions.md) for the sensor setup.

## Repo-wide records

| ADR | Decision | Status |
| :--- | :--- | :--- |
| [0001](#adr-0001-configuration-through-environment-variables) | Configuration through environment variables with local defaults | Accepted |
| [0002](#adr-0002-sensor-claim-and-admin-override) | Room assignment: claim from the Pi, admin override as correction | Accepted |
| [0003](#adr-0003-repo-layout-local-and-server) | Repo layout: one decision, two Docker directories | Accepted |
| [0004](#adr-0004-the-server-builds-from-source) | The server builds backend and frontend from source | Accepted |

## Foundational decisions

These predate the ADR directory and are recorded here only.

| Decision | Status |
| :--- | :--- |
| [Git Flow with `develop` and issue branches](#git-flow-with-develop-and-issue-branches) | Accepted |
| [Java 21, Spring Boot, package-by-feature](#java-21-spring-boot-and-package-by-feature) | Accepted |
| [React, Vite, and Tailwind for the frontend](#react-vite-and-tailwind-for-the-frontend) | Accepted |
| [Polyglot persistence: InfluxDB plus PostgreSQL](#polyglot-persistence-influxdb-plus-postgresql) | Accepted |
| [Keycloak with HdM LDAP federation](#keycloak-with-hdm-ldap-federation) | Accepted |
| [Test-driven development for the backend](#test-driven-development-for-the-backend) | Accepted |
| [CI builds images, the server only pulls](#ci-builds-images-the-server-only-pulls) | Superseded by ADR 0004 |

---

## ADR-0001: Configuration through environment variables

**Status:** Accepted (#309, July 2026). Full text: [`0001-configuration-via-environment-variables.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docs/adr/0001-configuration-via-environment-variables.md)

**Context.** Environment-dependent values sat all over the code. The InfluxDB connection was a literal in `application.yaml` and worked in Docker only through Spring's implicit relaxed binding. The CORS origins were hardcoded twice, in `CorsConfig` and in `WebSocketConfig`. Changing the deployment target meant editing code, when the repo was supposed to switch between local and server without a code change.

**Decision.** Every environment-dependent value is an explicit `${ENV:local-default}` property. The defaults produce a working local setup with no environment at all; deployments override through their `.env`. The CORS origins became one property (`occupi.cors.allowed-origins` / `CORS_ALLOWED_ORIGINS`) that both consumers share. Spring profiles switch security only, never URLs: `dev` is open, `prod` validates Keycloak JWTs. The default profile stays `dev`, and to offset that footgun the dev profile logs a loud warning at startup.

**Consequences.** `docker/server/.env.example` documents every knob in one place, and the two origin lists can no longer drift apart. Anyone introducing a new environment-dependent constant follows the same pattern; a literal in code counts as a bug.

---

## ADR-0002: Sensor claim and admin override

**Status:** Accepted (#310/#311, July 2026), replacing the earlier idea that a Pi knows only its device id and an admin does every assignment. Full text: [`0002-sensor-claim-and-override-mapping.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docs/adr/0002-sensor-claim-and-override-mapping.md)

**Context.** The backend trusted the `roomId` from the Pi payload without checking it. A typo in the Pi's `.env` wrote data under a tag that matched no room, and the dashboard stayed silently empty with no error anywhere. At the same time the normal case had to stay click-free: type the room number on the Pi, and data flows.

**Decision.** Two identities with a clear precedence.

- `SENSOR_ID` is the stable device identity. The panel has to address a Pi even when its room claim is wrong, and two Pis with the same wrong claim must stay distinguishable.
- `ROOM_ID` is a **claim**. If the room exists, data flows at once, with no admin step.
- An admin **override** corrects a wrong claim and remembers which claim it corrected (`claimed_at_override`). When the Pi reports a NEW claim, the override expires by itself: a freshly edited `.env` is newer operator intent than an old correction. Restarting a Pi with the same claim leaves the override alone.
- Overrides are real foreign keys with `RESTRICT`, so a room with assigned sensors cannot be deleted. The API answers `409` with the sensor list instead of leaving a dangling reference.
- **Unresolved** devices, whose claim matches no room, get their occupancy dropped and counted. The device stays visible through its registry row, its metrics stream, and `lastSeen`. There is no quarantine buffer, because InfluxDB 3 cannot re-tag, and no phantom tags in Grafana. The effective room goes into both the write and the broadcast, so the dashboard follows a correction live.
- Resolved assignments are cached with a TTL as a backstop and invalidated on an admin change. Unresolved ones are never cached, so "the room gets created later" heals itself with the next message.

**Consequences.** The old trap is impossible by construction: a wrong id is visible in the panel and fixable there. Historical points are not rewritten on a correction, which applies from that moment on. `/ws` stays unauthenticated for now; charset validation and an auto-register cap limit the damage, and real device authentication is tracked in #251.

---

## ADR-0003: Repo layout, local and server

**Status:** Accepted (#313/#314, July 2026), replacing the base + override + prod-overlay structure, whose files were deleted after the soak period on the VM (#318). Full text: [`0003-repo-layout-local-vs-server.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docs/adr/0003-repo-layout-local-vs-server.md)

**Context.** Cloning the repo meant starting mock senders separately, creating rooms by hand, wiring Grafana manually, and understanding an overlay web for the server. The goal: choosing the directory *is* the decision. Nothing to edit, no overlays, no `.env` files scattered around.

**Decision.**

- `docker/local/` runs out of the box from a committed `.env` that holds no secrets. The single expected edit is `MOCK_ROOMS`, and that same value drives both the simulated Pi fleet and the backend's room seed. The local realm carries test users plus HdM LDAP federation, Grafana is provisioned on `:3001`, and the dev profile is the default with auth one variable away. No fixed container names, so it collides with nothing.
- `docker/server/` is configured deliberately and completely: fill in `.env.example`, and `${VAR:?}` aborts on any missing required value. No silent default passwords. InfluxDB runs with token auth. Fixed `occupi-*` names, because the seed script and the deploy health checks depend on them.
- `docker/shared/` holds only the files both stacks reference (Postgres init, Grafana dashboard). It is not a stack of its own.
- `raspberry/docker/` runs exactly one sensor container for a real Pi.
- **Volume adoption.** Compose derives the project name from the directory, so moving to `docker/server/` would have created new, empty volumes and looked like data loss. The server stack pins `name: occupi` and adopts the existing names (`docker_influxdb3-data`, `docker_postgres-data`) as `external`, copying zero bytes. A fresh server creates those two volumes once with `docker volume create`.

**Consequences.** A fresh clone reaches a dashboard with live per-room data in three commands. Rolling back to the old compose structure stopped being an option with #318: going back means putting the server stack on an earlier commit and rebuilding, which is what the deploy automation does anyway. The volume names still carry the old project's prefix, otherwise the existing VM would lose its history.

---

## ADR-0004: The server builds from source

**Status:** Accepted (#314/#315, July 2026). Reverses the decision from #140 on purpose; `images.yml` (GHCR publishing) is gone without replacement. Full text: [`0004-server-builds-from-source.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/docs/adr/0004-server-builds-from-source.md)

**Context.** Vite burns the `VITE_*` URLs into the frontend bundle at build time, which tied the CI-built GHCR image to occupi.mi.hdm-stuttgart.de. A server "fully configurable through its `.env`" was not achievable with registry images for the frontend. For the history: #140 had banned builds on the server after a Maven build OOM-killed the swapless single-core VM, which is where GHCR came from in the first place.

**Decision.** `docker/server/compose.yml` builds backend and frontend with `build:`, and the `VITE_*` values come from `PUBLIC_HOST` in the server `.env`. `deploy/auto-deploy.sh` triggers on new commits instead of registry digests, builds **serially**, and rolls back by resetting to the last good commit when a health check goes red. The lesson from #140 is addressed head-on: a swap file is a documented prerequisite, and builds never run in parallel.

**Rejected alternative:** keep GHCR and configure the frontend at runtime (an `env.js` written at container start). Clean, with rollback in seconds, but it would have required an extra frontend feature and kept the registry dependency. The team chose source builds.

**Consequences.** Any host with a filled-in `.env` is deployable at once, and GHCR plus `images.yml` disappear (less infrastructure, no digest drift). The price: deploys take minutes instead of seconds, a rollback is a rebuild, and the VM needs its swap file, which is called out as a box in `deploy/README.md`.

---

## Git Flow with `develop` and issue branches

**Status:** Accepted

**Context.** Five people commit to one repository for a graded project with regular milestones. Without a shared convention, branch names and history drift, and reviewers cannot tell what a branch contains.

**Decision.** `develop` is the integration branch and the default. Every change starts as an issue, then a `type/short-description-#issue` branch off `develop`. Commits follow `<type>: <description> #<issue>`, and a CI check rejects commits that break the format. Branches come from `develop` only and merge back to `develop` only. `main` takes release merges with a SemVer tag.

**Consequences.** Branch names and commits link straight to issues, so the history reads as a list of decisions. The check script adds friction on malformed messages, which is the point. One stacked PR chain cost the team a history rewrite, which is why the rule against branching off a feature branch is now written down. The full flow lives on the [Git Workflow](Git-Workflow) page.

---

## Java 21, Spring Boot, and package-by-feature

**Status:** Accepted

**Context.** The backend ingests a real-time stream, stores time series, serves a REST API, and enforces auth. The team knows Java best, and the course centres on the Spring ecosystem.

**Decision.** Build the backend on Java 21 and Spring Boot 4. Organize code by domain feature rather than by technical layer, and program against service interfaces with separate implementations.

**Consequences.** Spring provides WebSocket/STOMP, Security, Data JPA, and validation out of the box, so the team writes domain code instead of plumbing. Feature packages keep each addition local: the forecast feature arrived without touching ingestion. The trade-off is a heavier runtime than a minimal framework would need, which the container memory limits keep in check. The first cut of the packages kept three technical packages next to the feature ones and needed a follow-up refactor (#307) to finish the job. See [Architecture](Architecture).

---

## React, Vite, and Tailwind for the frontend

**Status:** Accepted

**Context.** The dashboard repeats similar elements (room cards, tables) and needs fast iteration during an academic term. The data updates often, so the UI has to re-render cleanly.

**Decision.** Use React for the component model, Vite for the dev server and build, Tailwind for styling, Zustand for state, and Recharts for the occupancy chart and week-pattern heatmap.

**Consequences.** Component reuse cuts the work for repeated UI. Vite gives instant hot reload locally and a static bundle for production. Tailwind keeps styles next to the markup, so no separate CSS drifts. The cost is a build step, the usual React learning curve, and the build-time URL inlining that later forced [ADR 0004](#adr-0004-the-server-builds-from-source).

---

## Polyglot persistence: InfluxDB plus PostgreSQL

**Status:** Accepted

**Context.** Two kinds of data live in this system. Occupancy measurements arrive continuously, are queried by time window, and never change once written. Room metadata is small, relational, and edited by hand.

**Decision.** Store occupancy and Pi metrics in InfluxDB 3 Core, a time-series database. Store room metadata and the sensor registry in PostgreSQL via JPA. Reuse the same PostgreSQL instance for Keycloak's own database.

**Consequences.** Each store does what it is good at: InfluxDB handles high-rate append and time-window queries, PostgreSQL handles the relational room and sensor tables. Reusing one PostgreSQL container for both `occupi` and `keycloak` avoids a third data service. Two stores mean two backup and migration stories. InfluxDB 3 Core also brought two limits the team met the hard way, its missing compaction and its query file limit, which now shape every read window. The split is detailed on the [Data Model](Data-Model) page.

---

## Keycloak with HdM LDAP federation

**Status:** Accepted

**Context.** Users are HdM students and staff who already have credentials. The app must not store passwords and must respect role-based access, where admins manage rooms and everyone else reads.

**Decision.** Run Keycloak as the OAuth2 / OIDC provider with a realm that federates the HdM LDAP. The backend acts as a resource server and validates JWTs against Keycloak's JWKS. A converter maps `realm_access.roles` to Spring authorities, and room and sensor mutations require the `admin` role.

**Consequences.** Nobody manages a second password store, and the backend never sees credentials. Token validation is stateless, so the backend stays horizontally simple. Keycloak adds a container and its own configuration, and its realm import only ever runs against an empty database, so changes on the existing server go through the admin console. The open hardening items (PKCE instead of the password grant, issuer and audience validation, securing the Pi's `/ws`) sit in the Security Hardening milestone on [Roadmap & Known Issues](Roadmap-and-Known-Issues).

---

## Test-driven development for the backend

**Status:** Accepted

**Context.** The backend has logic that is easy to get subtly wrong: time conversion from InfluxDB, role mapping, the forecast window, security rules. Regressions in any of these are hard to spot by hand.

**Decision.** Write tests as features are built, covering the happy path, the boundaries, and the failure cases. Use JUnit 5 and Mockito for units, Spring Boot test slices for controllers and JPA, and Testcontainers for real InfluxDB integration tests. Skip a coverage tool by team decision and rely on per-feature test discipline plus the CI gate.

**Consequences.** A real InfluxDB integration test caught a time-type bug that unit mocks had hidden. Tests run on every backend push and block a red build. Writing tests alongside features costs time up front and saves it during refactors. The approach is detailed on the [Testing](Testing) page.

---

## CI builds images, the server only pulls

**Status:** Superseded by [ADR 0004](#adr-0004-the-server-builds-from-source) (July 2026)

**Context.** The production VM is a small LXC container with no swap. An on-server Maven build once exhausted its RAM and froze the host until a reboot (#140).

**Decision.** Build the backend and frontend images in GitHub Actions on every push to `develop`, push them to GHCR as public packages, and have the server pull them. The frontend image baked the production URLs at build time. The server never built.

**Why it was reversed.** That last sentence was the problem. Baking `VITE_*` into the image at build time tied the frontend to one hostname, so the server could not be configured through its `.env`. ADR 0004 moved the build back onto the server and answered the original OOM with a swap file and serial builds instead of a registry. `images.yml` and the GHCR packages are gone. The record stays here because the reasoning still explains why `deploy/auto-deploy.sh` builds one service at a time.
