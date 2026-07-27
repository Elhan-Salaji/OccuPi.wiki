# Glossary

Terms and acronyms used across this wiki and the codebase.

## Sensor and edge

| Term | Meaning |
| :--- | :--- |
| **mmWave** | Millimetre-wave radar (60 GHz here); senses movement and position without a camera |
| **IWR6843AOPEVM** | The Texas Instruments evaluation board OccuPi uses; AOP means antenna-on-package |
| **Overhead 3D People Tracking** | The TI firmware OccuPi runs, built for a ceiling-mounted sensor looking down |
| **Point cloud** | The set of reflection points the radar detects in a frame |
| **Target list** | The per-frame list of tracked targets; its length is the headcount |
| **TLV** | Type-Length-Value, the binary frame format the sensor streams over serial |
| **Chirp config** | The sensor profile file (`aop_overhead_3m_radial.cfg`) that sets range, mounting geometry, and boundary boxes |
| **Radial vs lateral** | Movement towards or away from the sensor versus across its view. Doppler only measures the radial part, which is why the wall mount failed |
| **CP2105** | The dual USB-to-UART bridge on the radar board; `if00` is the config port, `if01` the data port |
| **DBSCAN** | A clustering algorithm named in the original requirements; not used, since the sensor tracks on-chip |

## Assignment and registry

| Term | Meaning |
| :--- | :--- |
| **Sensor registry** | The PostgreSQL table of every device that has ever reported, with its claim, override, and last contact |
| **Claim** | The `ROOM_ID` a Pi reports from its `.env`. Treated as a proposal, not as truth |
| **Override** | An admin correction that redirects a device's data; it expires when the Pi reports a new claim |
| **Effective room** | The room a measurement actually lands in: the override if set, otherwise the claim |
| **Unresolved** | A device whose claim matches no room. Its points are dropped and counted, and it stays visible in the admin panel |

## Backend and data

| Term | Meaning |
| :--- | :--- |
| **STOMP** | Simple Text Oriented Messaging Protocol, used over the WebSocket for ingestion |
| **WebSocket** | A persistent two-way connection over HTTP; carries the STOMP stream |
| **SockJS** | A WebSocket fallback for browsers; the `/ws/occupancy` endpoint uses it |
| **InfluxDB** | The time-series database storing occupancy and metrics |
| **Measurement / tag / field** | InfluxDB terms: a table, an indexed label, and a value column |
| **Last value cache** | InfluxDB's in-memory cache of the newest row per tag, which serves every "latest per room" read |
| **Parquet file limit** | InfluxDB 3 Core writes a file per table every ten minutes and never compacts. `--query-file-limit` bounds how many one query may open, which is why every read window is capped |
| **FlightSQL** | The protocol Grafana uses to query InfluxDB 3 |
| **JPA** | Java Persistence API, used for the room and sensor tables in PostgreSQL |
| **DTO** | Data Transfer Object; the API exposes DTOs, not internal models |
| **Package-by-feature** | Grouping code by domain feature (occupancy, sensor, room) instead of by technical layer |

## Auth

| Term | Meaning |
| :--- | :--- |
| **OAuth2** | The authorization framework Keycloak implements |
| **OIDC** | OpenID Connect, the identity layer on top of OAuth2 |
| **JWT** | JSON Web Token, the signed access token Keycloak issues |
| **JWKS** | JSON Web Key Set, the public keys the backend uses to verify a JWT |
| **Keycloak** | The identity provider; runs the `occupi` realm and federates the HdM LDAP |
| **Realm** | A Keycloak tenant holding clients, roles, and users |
| **LDAP federation** | Keycloak delegating authentication to the existing HdM LDAP directory, read-only |
| **Resource server** | A service that accepts and validates JWTs; the backend acts as one |
| **Password grant / ROPC** | The login flow the frontend uses today; replacing it with Authorization Code plus PKCE is #254 |

## Project and operations

| Term | Meaning |
| :--- | :--- |
| **ADR** | Architecture Decision Record; see [Architecture Decision Records](Architecture-Decision-Records) |
| **SPA** | Single-page application; the React frontend |
| **Vite** | The frontend build tool and dev server. It inlines `VITE_*` values at build time, which shaped the deployment decision |
| **Zustand** | The frontend state-management library |
| **Mock fleet** | The simulated Pis in `docker/local/mock/`, one per `MOCK_ROOMS` entry |
| **Auto-deploy** | The systemd timer that builds and restarts the server on every new commit to `develop` |
| **LXC** | Linux container; the production host runs in a Proxmox LXC |
| **Flyway** | A database migration tool, planned to replace `ddl-auto=update` (#261) |
| **Testcontainers** | A library that runs real services (here InfluxDB) in tests |
| **GHCR** | GitHub Container Registry. Used until July 2026 and removed when the server moved back to source builds ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)) |
