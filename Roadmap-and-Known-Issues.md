# Roadmap & Known Issues

Where the project stands, what is planned, and the debt we know about. Issue numbers link to the [issue tracker](https://github.com/Elhan-Salaji/OccuPi/issues).

## Status by milestone

| Milestone | Open | Closed | State |
| :--- | ---: | ---: | :--- |
| Backend: Core Implementation | 3 | 34 | Done bar follow-ups |
| Frontend: Foundation | 0 | 10 | Done |
| Frontend: Core Pages | 2 | 25 | Two refinements remain |
| Frontend: Analytics & Advanced | 12 | 20 | In progress |
| Raspberry Pi: Sensor Validation | 1 | 8 | Physical calibration remains |
| System Integration & Go-Live | 0 | 12 | Live in production |
| Develop-Fixes | 0 | 26 | Done |
| Security Hardening | 17 | 2 | The largest open block |
| Dokumentation | 3 | 12 | In progress |
| DLC | 6 | 1 | Stretch scope |

## Planned work

### Security hardening

The biggest open block, opened as one audit (#263) and split into individual issues.

- Authenticate the Pi's STOMP ingestion channel; `/ws` is open to the internet (#251), and inbound messages are not validated, bounded, or rate-limited (#252).
- Switch the frontend login from the password grant to Authorization Code with PKCE (#254), stop storing JWTs in localStorage, and add a Content-Security-Policy (#256).
- Validate the JWT issuer and audience, not only the signature (#257).
- Set JPA `ddl-auto=validate` in prod and introduce Flyway migrations (#261).
- Make the secured profile the default so `dev` must be explicit (#151), and run the backend container as a non-root user (#152).
- Bind parameters in InfluxDB queries instead of interpolating strings (#149), and clamp time-range parameters to sane maxima (#259).
- Enable InfluxDB authentication everywhere and segment the Docker network (#260); the server stack already runs with token auth.
- Stop exposing the OpenAPI docs publicly in prod (#258).
- Add Nginx security headers (#187), pin TLS protocols and ciphers with OCSP stapling (#262), enable Keycloak brute-force protection (#253), and harden host SSH with a firewall (#255).

### Frontend

- Live updates for the room list when rooms are created, edited, or deleted (#241, #242).
- Opening hours per building and per room, greying out closed hours in the heatmap (#229, #230, #231, #232).
- A sensor connectivity indicator on the room cards (#216) and a sensor assignment section in the admin panel (#319).
- Chart refinements: load chart and heatmap together to avoid flicker (#217), a draggable divider between history and forecast (#218), disable click interactions on the chart (#213), load the week-pattern heatmap separately so the detail view opens instantly (#283).
- Drag-and-drop grid layout for dashboard widgets (#195), bulk delete for rooms (#225), a placeholder logo (#215).
- Translate the remaining English UI strings to German (#196), and wire up or remove the "Angemeldet bleiben" checkbox (#190).
- Cleanup pass for the new stacks (#320).

### Backend

- Persist pinned dashboard rooms per user (#292).
- Swap the validate and timestamp-assignment order in `MetricsRepository` (#186).
- Finish the JUnit test follow-ups (#3).

### Raspberry Pi

- Physical placement, tilt, and boundary-box calibration for a real room (#108).

### Documentation

- Final project documentation for submission (#76), the AI tool usage account (#72), and the individual reflection per team member (#77).

## Known issues and technical debt

| Item | Detail | Tracking |
| :--- | :--- | :--- |
| `/ws` unauthenticated | Ingestion is open even in prod. Mitigated by ingest-id charset validation and the registry's auto-register cap, but any reachable client can mint sensor ids and inject counts | #251 |
| No inbound rate limit | A sender can push at any rate; nothing bounds message size or frequency | #252 |
| `ddl-auto=update` in production | Hibernate auto-schema is fragile for prod; no migration tool yet | #261 |
| Historical points are never re-tagged | Reassigning a sensor applies from that moment on. Whatever a wrongly-claimed device wrote before the correction stays under the old room id, because InfluxDB 3 cannot rewrite tags | by design ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)) |
| Infra updates are manual | Auto-deploy only touches backend and frontend. InfluxDB, Postgres, and Keycloak version bumps and the InfluxDB resource cap need a manual `docker compose up -d <service>` | by design |
| Silent drop on bad payloads | The STOMP converter returns `null` on malformed JSON and the message vanishes without a log line | logging fix |
| SQL via string interpolation | The occupancy, metrics, and forecast queries build SQL with the room or sensor id; a charset guard limits it, but bound parameters would be safer | #149 |
| No frontend tests | Lint and the `tsc` type check are the only automated gates on the SPA | test gap |
| No metrics integration test | Occupancy, chart, and forecast have Testcontainers tests against a real InfluxDB; the metrics pipeline does not | test gap |
| InfluxDB file limit is a shared constraint | Every read window cap and `--query-file-limit 10000` depend on each other; widening one without redoing the file arithmetic breaks the dashboard | by design, background in #294 |

## What we would do differently

- Add Flyway from the start instead of relying on `ddl-auto=update`, so the production schema is versioned.
- Treat the room id from a device as untrusted from day one. The silent-typo trap cost real debugging time before the registry replaced it.
- Secure the `/ws` ingestion endpoint with a device credential before putting it on the public internet, rather than as a follow-up.
- Read InfluxDB 3 Core's compaction and file-limit behaviour before building read paths on top of it. Both limits were found through an outage rather than through the documentation.
- Log discarded STOMP payloads, since a silent drop made one bug hard to find.
- Decide the frontend's build-time versus runtime configuration early. Baking `VITE_*` URLs into a registry image forced a full reversal of the deployment approach later ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)).
