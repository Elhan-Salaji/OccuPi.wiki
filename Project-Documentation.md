# Project Documentation

The summary view of OccuPi: what it does, how you start it, which decisions shaped it, what it does not do, and what the team would build differently. Every section links to the page or file that carries the detail.

## What the project does

OccuPi counts how many people are in a room at HdM Stuttgart and shows that count, its history, and a weekly pattern on a web dashboard. A ceiling-mounted 60 GHz mmWave radar tracks people on the chip, a Raspberry Pi reads the number of tracked targets per frame, and only that number leaves the room. No camera, no microphone, no point cloud, no personal data.

The system runs in production at [occupi.mi.hdm-stuttgart.de](https://occupi.mi.hdm-stuttgart.de), reachable from the HdM network or over VPN.

| Question | Page |
| :--- | :--- |
| How the parts fit together | [Architecture](Architecture) |
| What is stored, and where | [Data Model](Data-Model), [Privacy & GDPR](Privacy-and-GDPR) |
| What the API offers | [API Reference](API-Reference) |
| What was asked for, and what changed | [Requirements](Requirements) |

## How you start it

A fresh clone reaches a running dashboard with live data in three commands, without hardware:

```bash
git clone https://github.com/Elhan-Salaji/OccuPi.git
cd OccuPi/docker/local
docker compose up -d --build
```

A simulated Pi fleet sends immediately and the backend seeds the matching rooms, so http://localhost:3000 shows per-room occupancy without a single click. The one value worth touching is `MOCK_ROOMS` in the committed `docker/local/.env`.

The server runs the same services from `docker/server/`, where every value is required and nothing has a silent default. Details: [Local Development](Local-Development), [Deployment](Deployment), and the READMEs in `docker/`.

## The architectural decisions and how they were realized

The numbered records live in [`docs/adr/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/docs/adr); the [Architecture Decision Records](Architecture-Decision-Records) page summarizes them in English along with the earlier stack choices.

| Decision | How it shows up in the code |
| :--- | :--- |
| **Package by domain feature** | `feature/occupancy`, `feature/sensor`, `feature/room` and the rest each own their ingestion, persistence, and read API. Adding the forecast feature touched no existing package. The first cut kept technical packages (`receiver`, `database`, `provider`) and needed a follow-up refactor (#307) to finish the job. |
| **Program against interfaces** | Every service is a `*Service` / `*ServiceImpl` pair. Controllers hold the interface, Spring injects the implementation, tests inject a mock. |
| **Polyglot persistence** | Occupancy and Pi metrics go to InfluxDB 3, room metadata and the sensor registry to PostgreSQL through JPA. Keycloak reuses the same PostgreSQL instance. |
| **Configuration outside the code** ([ADR 0001](Architecture-Decision-Records#adr-0001-configuration-through-environment-variables)) | Every environment-dependent value is an `${ENV:local-default}` property. The CORS origins became one property shared by the HTTP config and the WebSocket handshake, so the two lists can no longer drift apart. |
| **A device's room id is a claim, not truth** ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)) | The sensor registry resolves each claim, an admin override corrects a wrong one and expires when the Pi reports a new claim, and an unresolved device has its points dropped, counted, and shown in the admin panel. |
| **The directory is the decision** ([ADR 0003](Architecture-Decision-Records#adr-0003-repo-layout-local-and-server)) | `docker/local/` and `docker/server/` are complete stacks. No overlays, no assembling a `.env` by hand. |
| **The server builds from source** ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)) | Vite inlines its URLs at build time, so a registry image was locked to one hostname. The deploy script builds on the box, serially, with a swap file as the prerequisite and a health-gated rollback. |
| **Privacy by design** | Anonymization happens on the sensor. The stored row holds a room id, a device id, a count, and a time. |
| **Test as you build** | 48 backend test classes across unit, slice, security, and Testcontainers integration levels, plus pytest suites for the Pi sender and the mock fleet. |

## Known issues

The honest list, kept current on [Roadmap & Known Issues](Roadmap-and-Known-Issues) and in the README's "Known gaps" section.

- **WebSocket ingestion is unauthenticated.** `/ws` is public even in prod, because the Pi holds no token. Ingest-id charset validation and a cap on auto-registration limit the damage; per-device credentials are #251, rate limiting #252.
- **Schema management uses JPA `ddl-auto=update`.** No migration tool yet (#261).
- **Historical points are never re-tagged.** Reassigning a sensor applies from that moment on, because InfluxDB 3 cannot rewrite tags on existing points.
- **Infrastructure updates are manual by design.** Auto-deploy only recreates backend and frontend, so version bumps and the InfluxDB resource cap need a manual `docker compose up -d <service>`.
- **A malformed STOMP payload is dropped silently.** The converter returns `null` without a log line, which makes a bad frame hard to diagnose.
- **The frontend has no automated tests** beyond lint and the `tsc` type check.
- **The largest open block is security hardening**: 17 issues, opened as one audit (#263) and split up.

## What we would do differently

- **Treat data from a device as untrusted from day one.** The backend first believed the room id a Pi sent. A typo in one `.env` wrote points under a tag no room matched, and the dashboard stayed silently empty with no error anywhere. Finding that cost real debugging time, and the fix (claim, override, unresolved) is the piece of the design the team is happiest with. It should have been the first design, not the second.
- **Read the datastore's operational limits before building read paths on it.** InfluxDB 3 Core never compacts its parquet files and refuses queries that open too many. The team met both through an outage: an unbounded "latest per room" query pinned the single-core VM's CPU and took the machine down including SSH (#273), and the file limit broke the dashboard once enough history existed (#294). Every read window cap in the backend exists because of those two days.
- **Decide build-time versus runtime configuration for the frontend early.** Baking `VITE_*` URLs into a CI-built image tied the whole deployment to one hostname and forced a full reversal of the delivery approach months later.
- **Add Flyway from the start** instead of relying on `ddl-auto=update`, so the production schema is versioned rather than inferred.
- **Log what you discard.** The silent `null` from the STOMP converter turned one bad payload into a long search.
- **Make the local setup work on day one.** For a long time, running the project meant starting mock senders separately, creating rooms by hand, and wiring Grafana manually. Collapsing that into one command was worth more to the team's own velocity than it looked when it was scheduled.

## Reflection per contributor

Individual reflections live on the [Reflection](Reflection) page.

## Where everything is

| Area | Location |
| :--- | :--- |
| Quick start, configuration reference, known gaps | [`README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/README.md) |
| Workflow and branching rules | [`CONTRIBUTING.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CONTRIBUTING.md) |
| Changes per version | [`CHANGELOG.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/CHANGELOG.md) |
| Architecture decisions | [`docs/adr/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/docs/adr) |
| Backend-internal decisions | [`backend/docs/decisions.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/backend/docs/decisions.md) |
| Sensor physics, mounting, data format | [`raspberry/docs/`](https://github.com/Elhan-Salaji/OccuPi/tree/develop/raspberry/docs) |
| Deploy and demo seed | [`deploy/README.md`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/deploy/README.md) |
| How AI tools were used | [AI Tool Usage](AI-Tool-Usage) |
