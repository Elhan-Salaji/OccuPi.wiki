# Project Documentation

The submission document for OccuPi. It describes what the system does, how to run it, which architectural decisions shaped it and how they were implemented, what is knowingly left undone, and what the team would do differently. Every section links to the page that carries the detail.

- [What OccuPi does](#what-occupi-does)
- [Running it](#running-it)
- [Architecture: decisions and principles](#architecture-decisions-and-principles)
- [How the principles show up in the code](#how-the-principles-show-up-in-the-code)
- [Quality gates](#quality-gates)
- [Known issues and technical debt](#known-issues-and-technical-debt)
- [What we would do differently](#what-we-would-do-differently)
- [Team and reflections](#team-and-reflections)

---

## What OccuPi does

OccuPi answers one question for a student at HdM Stuttgart: is this room free right now. A ceiling-mounted TI IWR6843 mmWave radar counts the people in a room, a Raspberry Pi turns each radar frame into a single number, and a web dashboard shows that number per room, live, next to the room's capacity.

The radar is the point. A camera would answer the same question and create a privacy problem that no amount of policy fixes. Radar returns reflections, not images, and the Pi reduces them to a count before anything leaves the device. What crosses the network is a room id, a sensor id, a count, and a timestamp. Nothing that identifies a person exists at any point in the chain, so there is nothing to leak, anonymize, or delete on request. The detail is on [Privacy & GDPR](Privacy-and-GDPR).

Beyond the live count the system stores history, so it also shows how a room filled over the last day, what an average week looks like per room, and a short forecast derived from that history. Administrators manage rooms and see which sensors are reporting.

The system runs in production at `occupi.mi.hdm-stuttgart.de` (HdM network or VPN), fed by simulated sensors plus the real Pi hardware.

**The pipeline.** Radar → Pi (parses the TLV frame, takes the tracked-target count) → STOMP over WebSocket → Spring Boot backend (resolves which room the device feeds, stores the point) → InfluxDB for the time series and PostgreSQL for room metadata → REST for reads and a WebSocket push for live updates → React dashboard. [Architecture](Architecture) has the diagrams.

## Running it

**Locally, three commands, no hardware.** Docker with Compose v2 is the only prerequisite.

```bash
git clone https://github.com/Elhan-Salaji/OccuPi.git
cd OccuPi/docker/local
docker compose up -d --build
```

The dashboard is then on `http://localhost:3000` with live data and without a single click. A simulated Pi fleet starts sending immediately, and the same `MOCK_ROOMS` value that defines the fleet also seeds those rooms into PostgreSQL, so there is no empty-state to click through. Keycloak, Grafana, InfluxDB, and PostgreSQL come up with it. [Local Development](Local-Development) covers the service URLs, the auth flow, and how to reset.

**In production.** `docker/server/` is the same set of services configured deliberately: every value is required in its `.env` and the stack refuses to start when one is missing, InfluxDB runs with token auth, and only nginx is exposed. A systemd timer deploys every merge to `develop` within about five to ten minutes, health-gated, with an automatic rollback to the last good commit. [Deployment](Deployment) is the operator guide.

The repository's root `README.md` carries both paths in full, including the real Raspberry Pi setup.

## Architecture: decisions and principles

Four decisions shaped the system more than any others. All are recorded as ADRs with their context, the alternatives, and the consequences; seven further foundational decisions from before the ADR directory existed are recorded alongside them on [Architecture Decision Records](Architecture-Decision-Records).

**Configuration through environment variables with local defaults** ([ADR 0001](Architecture-Decision-Records#adr-0001-configuration-through-environment-variables)). Environment-dependent values had been literals in `application.yaml` and hardcoded twice for CORS. Every such value became an explicit `${ENV:local-default}` property, where the defaults produce a working local system with no environment at all and deployments override through their `.env`. Spring profiles switch security only, never URLs. Changing the deployment target now touches no code.

**The room id from a device is a claim, not a fact** ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)). The backend used to write whatever room id a Pi sent. One typo in one `.env` wrote measurements under a tag matching no room, and the dashboard stayed empty with no error anywhere to search for. The replacement splits identity in two: `SENSOR_ID` is the stable device, `ROOM_ID` is a proposal. If the room exists the data flows with no admin step; if it does not, the device appears in the admin panel as `UNRESOLVED` with a counter of what it dropped. An administrator can override the claim, and that override expires by itself when the device reports a new one, because a freshly edited `.env` is newer operator intent than an old correction.

**One directory per environment** ([ADR 0003](Architecture-Decision-Records#adr-0003-repo-layout-local-and-server)). An overlay structure had meant reading three compose files to know what ran. `docker/local/` and `docker/server/` are now independent: choosing the directory is the decision. Local ships a committed `.env` with no secrets and every port on localhost; server requires every value and binds everything to 127.0.0.1 behind nginx.

**The server builds from source** ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)). Vite inlines `VITE_*` URLs at build time, so a CI-built frontend image was permanently tied to one hostname, which made "configurable through its `.env`" impossible. This reversed an earlier decision (#140) that had banned on-server builds after a Maven build exhausted the swapless VM's RAM. That original problem is answered directly instead of avoided: a swap file is a documented prerequisite and the deploy script builds one service at a time.

**The architectural pattern** is a layered architecture inside a package-by-feature structure. Each feature package (`occupancy`, `metrics`, `room`, `sensor`, `chart`, `forecast`, `authentication`) owns its ingestion, persistence, and read API, so a change to one domain stays in one directory. Two cross-feature edges survive deliberately and are documented rather than hidden. The reasoning is on [Architecture](Architecture).

## How the principles show up in the code

**SOLID.** [Coding Guidelines](Coding-Guidelines) walks each of the five principles against real classes in this codebase rather than generic examples: what single responsibility means for `SensorRegistryServiceImpl`, where the open/closed principle actually applies here, and which interfaces exist because something needed substituting rather than out of habit.

**Exchangeability.** Ten of the twelve backend services sit behind an interface with the implementation named `*Impl`, so a caller depends on `RoomService` rather than on how rooms are stored. The two exceptions are the write-path services `OccupancyService` and `MetricsService`, which are concrete classes with a single caller each on the ingestion path. Persistence is isolated per feature in its own repository, which is what kept the InfluxDB work a local change. The frontend talks to the backend through one Axios client in `utils/api.ts`, which is also where the JWT is stamped onto every request.

**Communication between components** is documented end to end on [Architecture](Architecture): STOMP destinations for ingestion (`/app/data`, `/app/metrics`), the `/topic/occupancy` broadcast the browser subscribes to, and the REST surface under `/api`. [API Reference](API-Reference) documents every endpoint with its auth requirement and explains why reads are synchronous and ingestion is asynchronous, twice over: the Pi sends and expects no reply, and the backend's handler thread hands the point to an in-memory queue that a scheduled task drains in batches rather than writing to InfluxDB inline.

**Code documentation.** The rule the team follows is that comments carry the why, never the what. A Javadoc block explains a constraint a reader cannot infer, such as why the cache initializer imports constants from two repositories, or why unresolved devices are never cached. "The code is self-explanatory" was not accepted as a reason to leave a decision unrecorded, which is why the ADRs and the two decision logs exist at all.

**Configuration and secrets.** Secrets live in git-ignored `.env` files. `docker/local/.env` is committed on purpose and contains none, which is what makes the three-command start possible without handing out credentials.

## Quality gates

**Tests.** 268 tests across 47 classes, green in CI with nothing skipped. The suite is layered: unit tests with mocked collaborators, `@WebMvcTest` slices for controllers, validation and method-security tests per endpoint, `@DataJpaTest` against H2 for repositories, and Testcontainers integration tests that run a real InfluxDB 3 for the read path. That last group exists because a mocked InfluxDB had already hidden a time-conversion bug from us. [Testing](Testing) documents the levels, the F.I.R.S.T. properties the suite is written against, and the gaps that remain.

**CI.** Four GitHub Actions workflows: backend tests, frontend lint and build, both Python suites, and a commit-message check that enforces `type: description #issue`. Each runs only when its own area changed. A failing job blocks the merge. [CI/CD](CI-CD) has the pipeline diagram and the reasoning.

**Containers.** The whole application is containerized and starts from one `compose.yml` per environment, including the databases, Keycloak, Grafana, and the simulated sensor fleet.

**Git.** Issue first, one branch per issue named `type/short-description-#issue`, small commits pushed one at a time, pull request against `develop`, merge commit. Tags follow SemVer and the changelog is maintained per pull request. [Git Workflow](Git-Workflow) documents it; the CI check enforces the part that can be enforced.

## Known issues and technical debt

These are current and tracked, not aspirational. The full table with tracking issues is on [Roadmap & Known Issues](Roadmap-and-Known-Issues); the ones that matter most:

- **`/ws` ingestion is unauthenticated,** in production as well. Charset validation on the ingest id and a cap on auto-registration limit the damage, but any client that can reach the endpoint can mint a sensor id and inject counts (#251).
- **Nothing rate-limits or bounds inbound messages** (#252).
- **Security hardening was scoped and then deferred.** Seventeen issues describe the measures; the work was ranked below finishing the functional system. This was a decision, not an oversight, and it is the largest gap in the project.
- **Schema management uses `ddl-auto=update`** with no migration tool (#261).
- **SQL is built by string interpolation** in the occupancy, metrics, and forecast queries. A charset guard limits the exposure; bound parameters would be correct (#149).
- **Historical points are never re-tagged.** Reassigning a sensor applies from that moment on, because InfluxDB 3 cannot rewrite tags. By design, recorded in ADR 0002.
- **The frontend has no automated tests** beyond lint and the type check.
- **A malformed STOMP payload is dropped without a log line,** which made one bug hard to find.

## What we would do differently

- Treat a device's room id as untrusted from the first line of the ingestion path. The claim-and-override model only exists because the silent-typo trap cost real debugging time first; it should have been the initial design rather than the repair.
- Secure `/ws` with a device credential before putting it on the public internet, not as a follow-up.
- Add Flyway from the start instead of relying on `ddl-auto=update`, so the production schema is versioned.
- Read InfluxDB 3 Core's compaction and file-limit behaviour before building read paths on it. Both limits were found through an outage that took the server down, not through the documentation.
- Decide the frontend's build-time versus runtime configuration early. Baking `VITE_*` URLs into a registry image forced a full reversal of the deployment approach later.
- Log discarded payloads instead of dropping them silently.
- Schedule security work into the middle of the project rather than the end, where it competes with finishing features and loses.

## Team and reflections

Five people built OccuPi between March and July 2026. Each member's individual reflection — what they learned, where their gaps still are, and where they pushed past their comfort zone — is on [Reflection](Reflection).

How AI tools were used across the project, with the results, the failures, and the risks, is documented on [AI Tool Usage](AI-Tool-Usage).

---

**Reading further:** [Home](Home) maps the whole wiki. The most useful next pages are [Architecture](Architecture) for the system shape, [Requirements](Requirements) for the specification and its traceability to issues, and [Getting Started](Getting-Started) for a first run.
