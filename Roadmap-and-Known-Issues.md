# Roadmap & Known Issues

Where the project stands, what is planned, and the debt we know about. Issue numbers link to the [issue tracker](https://github.com/Elhan-Salaji/OccuPi/issues).

## Status by milestone

| Milestone | Open | State |
| :--- | :--- | :--- |
| Backend: Core Implementation | 1 | Done bar test follow-ups (#3) |
| Frontend: Foundation | 0 | Done |
| Frontend: Core Pages | 2 | Filters remain (#47, #48) |
| Frontend: Analytics & Advanced | 5 | In progress |
| System Integration & Go-Live | 1 | Live in production (#96) |
| Raspberry Pi: Sensor Validation | 3 | Physical calibration remains |
| Dokumentation | 15 | In progress (this wiki covers much of it) |

## Planned work

### Frontend
- Grafana integration for the analytics view (#50)
- Analytics page layout (#53)
- WebSocket real-time updates so the dashboard refreshes without polling (#54)
- Admin panel for room management in the UI (#55)
- Data export through the API (#56)
- Time filter and room filter components (#47, #48)

### Raspberry Pi
- Real-time point cloud and target visualizer for sensor tuning (#107)
- Physical placement, tilt, and boundary-box calibration for a real room (#108)
- Pi metrics over STOMP, end to end (#110)

### Backend hardening
- Make the secured profile the default, so dev must be explicit (#151)
- Central REST error handling and request validation, returning `400` instead of `500` (#150)
- Bind parameters in InfluxDB queries instead of interpolating strings (#149)
- Run the backend container as a non-root user (#152)

### Documentation
- Final project documentation for submission (#76)
- Individual reflection per team member (#77)
- The remaining documentation issues (#63–#75), several of which these wiki pages address

## Known issues and technical debt

Found during a full audit that ran the stack and checked real behaviour against the docs.

| Item | Detail | Tracking |
| :--- | :--- | :--- |
| Forecast bypasses the repository | `ForecastServiceImpl` uses `InfluxDBClient` directly and builds SQL itself; the provider does it correctly through a repository | refactor |
| SQL via string interpolation | `OccupancyRepository` and the forecast query build SQL with the room id; a regex guards it, but bound parameters would be safer | #149 |
| Metrics pipeline is write-only | The backend stores Pi metrics but has no read method or endpoint; reads would go through Grafana today | scope decision |
| Silent drop on bad payloads | The STOMP converter returns `null` on malformed JSON and the message vanishes without a log line | logging fix |
| `ddl-auto=update` in production | Hibernate auto-schema is fragile for prod; move to Flyway migrations | migration |
| InfluxDB without auth | Runs `--without-auth`; network-isolated today, but token auth is the goal | hardening |
| `/ws` unauthenticated | The Pi holds no token, so ingestion is open; add a Pi token | hardening |
| CorsConfig placement | Sits in `com.occupi.app` rather than a feature package, a small deviation from package-by-feature | minor |

## What we would do differently

- Add Flyway from the start instead of relying on `ddl-auto=update`, so the production schema is versioned.
- Route the forecast feature through a repository like the provider, so no feature touches InfluxDB directly.
- Secure the `/ws` ingestion endpoint with a Pi token from day one.
- Log discarded STOMP payloads, since a silent drop made one bug hard to find.
- Use bound query parameters everywhere rather than building SQL from strings.
