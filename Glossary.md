# Glossary

Terms and acronyms used across this wiki and the codebase.

| Term | Meaning |
| :--- | :--- |
| **mmWave** | Millimetre-wave radar (60 GHz here); senses movement and position without a camera |
| **IWR6843AOPEVM** | The Texas Instruments evaluation board OccuPi uses; AOP means antenna-on-package |
| **Point cloud** | The set of reflection points the radar detects in a frame |
| **People-tracking firmware** | TI firmware on the sensor that turns the point cloud into tracked targets on-chip |
| **Target list** | The per-frame list of tracked targets; its length is the headcount |
| **TLV** | Type-Length-Value, the binary frame format the sensor streams over serial |
| **Chirp config** | The sensor profile file (`AOP_6m_default.cfg`) that sets range and boundary boxes |
| **DBSCAN** | A clustering algorithm named in the original requirements; not used, since the sensor tracks on-chip |
| **STOMP** | Simple Text Oriented Messaging Protocol, used over the WebSocket for ingestion |
| **WebSocket** | A persistent two-way connection over HTTP; carries the STOMP stream |
| **SockJS** | A WebSocket fallback for browsers; the `/ws/occupancy` endpoint uses it |
| **OAuth2** | The authorization framework Keycloak implements |
| **OIDC** | OpenID Connect, the identity layer on top of OAuth2 |
| **JWT** | JSON Web Token, the signed access token Keycloak issues |
| **JWKS** | JSON Web Key Set, the public keys the backend uses to verify a JWT |
| **Keycloak** | The identity provider; runs the `occupi` realm and federates the HdM LDAP |
| **Realm** | A Keycloak tenant holding clients, roles, and users |
| **LDAP federation** | Keycloak delegating authentication to the existing HdM LDAP directory |
| **Resource server** | A service that accepts and validates JWTs; the backend acts as one |
| **InfluxDB** | The time-series database storing occupancy and metrics |
| **Measurement / tag / field** | InfluxDB terms: a table, an indexed label, and a value column |
| **JPA** | Java Persistence API, used for the room metadata in PostgreSQL |
| **DTO** | Data Transfer Object; the API exposes DTOs, not internal models |
| **Package-by-feature** | Grouping code by feature (room, receiver, forecast) instead of by layer |
| **ADR** | Architecture Decision Record; see [Architecture Decision Records](Architecture-Decision-Records) |
| **SPA** | Single-page application; the React frontend |
| **Vite** | The frontend build tool and dev server |
| **Zustand** | The frontend state-management library |
| **GHCR** | GitHub Container Registry, where the built images are stored |
| **LXC** | Linux container; the production host runs in a Proxmox LXC |
| **Flyway** | A database migration tool, planned to replace `ddl-auto=update` |
| **Testcontainers** | A library that runs real services (here InfluxDB) in tests |
