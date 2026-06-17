# Architecture

OccuPi is a small distributed system with four moving parts: a radar sensor, an edge device that parses it, a backend that stores and serves the data, and a web client that shows it. This page describes how those parts fit together, the patterns that shape the backend, and how the components talk to each other.

## System context

```mermaid
flowchart TB
    student(["Student / staff"])
    admin(["Room admin"])
    ldap[["HdM LDAP"]]

    subgraph OccuPi
        sensor["mmWave sensor + Raspberry Pi"]
        backend["OccuPi backend"]
        frontend["OccuPi web app"]
        grafana["Grafana"]
    end

    sensor -->|"occupancy counts"| backend
    student -->|"view live occupancy"| frontend
    admin -->|"manage rooms"| frontend
    frontend -->|"REST + JWT"| backend
    frontend -->|"login"| ldap
    grafana -->|"analytics"| backend
```

A room gets a sensor. People walk in and out. The dashboard shows the current count and the history. An admin keeps the room list (name, building, floor, capacity) up to date. Login goes through Keycloak, which federates the existing HdM LDAP, so nobody manages a second set of credentials.

## Containers

```mermaid
flowchart LR
    subgraph edge["Edge (per room)"]
        radar["TI IWR6843AOP\nradar"]
        pi["Raspberry Pi\nPython sender"]
        radar -->|"serial UART"| pi
    end

    subgraph host["Server (Docker)"]
        be["backend\nSpring Boot :8080"]
        fe["frontend\nNginx + SPA :3000"]
        kc["keycloak :8180"]
        influx[("influxdb :8181")]
        pg[("postgres :5432")]
    end

    nginx["Host Nginx\nTLS :443"]
    grafana["Grafana"]
    browser(["Browser"])

    pi -->|"STOMP / WS /ws"| be
    browser --> nginx
    nginx -->|"/"| fe
    nginx -->|"/api, /ws"| be
    nginx -->|"/auth"| kc
    be --> influx
    be --> pg
    kc --> pg
    be -.->|"JWKS"| kc
    grafana --> influx
```

Each container runs from one image. The backend and frontend images are built in CI and pulled from GHCR; the data stores and Keycloak use upstream images. The host Nginx terminates TLS and routes by path. InfluxDB and PostgreSQL never get a public port. See [Deployment](Deployment) for the exact bindings.

## Components

### Backend (package-by-feature, `com.occupi.feature.*`)

| Feature package | Responsibility |
| :--- | :--- |
| `receiver` | Accepts STOMP messages from the Pi (`/app/data`, `/app/metrics`), validates and forwards them |
| `database` | InfluxDB access: occupancy and metrics models, repositories, services |
| `provider` | Read-only REST API that serves the latest occupancy to the frontend |
| `forecast` | Predicts occupancy from weighted historical averages |
| `room` | Room metadata CRUD, persisted in PostgreSQL via JPA |
| `authentication` | Keycloak JWT validation, role mapping, dev/prod security profiles |

Each feature owns its controllers, services, DTOs, and (where relevant) its persistence. Cross-cutting CORS config sits in `com.occupi.app`.

### Edge (`raspberry/`)

| Module | Responsibility |
| :--- | :--- |
| `sensor/receiver.py` | Configures the radar from a chirp config and parses the binary TLV frame format |
| `sensor/metrics.py` | Tracks throughput, queue depth, and processing latency |
| `sender/processor.py` | Maps a parsed frame to the `SensorData` payload |
| `main.py` | Bounded queue, background sender thread, auto-reconnect, mock mode |

The radar runs Texas Instruments people-tracking firmware. It emits a target list per frame, and the Pi reads the detected-track count from that list. The clustering happens on the sensor, so the Pi stays light: parse, count, send.

### Frontend (`frontend/src/`)

A React single-page app with four routes: `Login`, `Dashboard`, `Rooms`, and `Analytics`. State lives in Zustand stores (`useAuthStore`, `useRoomStore`). An Axios client stamps the Keycloak JWT onto every request and redirects to `/login` on a `401`.

## Architecture pattern and why

The backend follows a **layered architecture** inside a **package-by-feature** structure.

Layers run controller, then service, then repository. Controllers handle HTTP and STOMP. Services hold the logic. Repositories own data access. Each service has an interface plus an implementation (`RoomService` / `RoomServiceImpl`), so callers depend on the contract, not the class.

Package-by-feature groups code by what it does for the user, not by technical layer. The room feature keeps its controller, service, repository, entity, and DTOs in one package. Two reasons drove this:

1. A change to one feature touches one package. Adding the forecast feature did not edit the receiver or room code.
2. The boundaries match the requirements. Someone reading the requirements can open the matching package and find the whole vertical slice.

The alternative, package-by-layer (`controllers/`, `services/`, `repositories/`), spreads a single feature across the tree and grows coupling as the project grows. For a system that started small and gained features one issue at a time, feature packages kept each addition local.

## Component communication

Sensor data flows in over STOMP. The frontend reads over REST. The two paths stay separate, which keeps the write side (high-frequency ingestion) from interfering with the read side (user requests).

### Ingestion: sensor to storage

```mermaid
sequenceDiagram
    participant Radar as mmWave radar
    participant Pi as Raspberry Pi
    participant R as Receiver (/app/data)
    participant Svc as SensorDataService
    participant Influx as InfluxDB

    Radar->>Pi: radar frame (serial)
    Pi->>Pi: parse TLV, read track count
    Pi->>R: STOMP SEND /app/data (SensorData JSON)
    R->>Svc: handle(SensorData)
    Svc->>Influx: write occupancy point
```

### Login and an authenticated read

```mermaid
sequenceDiagram
    participant U as Browser (React)
    participant KC as Keycloak (/auth)
    participant API as Backend (/api)

    U->>KC: POST token (password grant, HdM credentials)
    KC->>KC: federate HdM LDAP, issue JWT
    KC-->>U: access_token (JWT)
    U->>API: GET /api/rooms (Bearer JWT)
    API->>KC: fetch JWKS (cached)
    API->>API: verify signature, map realm_access.roles
    API-->>U: 200 with room list
```

The backend validates the JWT against Keycloak's JWKS endpoint (`jwk-set-uri`) rather than the issuer URL, so the internal Docker hostname and the public hostname stay decoupled. The [API Reference](API-Reference) lists every endpoint and payload; [Concurrency](Concurrency) covers the threading on both the Pi and the broker.

## Modularization and dependencies

- Features depend on the `database` package for storage and on `authentication` for security rules. They do not depend on each other.
- DTOs sit at the edges. The `provider` feature returns `OccupancyResponse`, never the internal `OccupancyData`, so the storage shape can change without breaking the API.
- The frontend depends on the backend only through the REST contract. Swapping the storage engine behind a repository would not reach the client.

For the reasoning behind the stack and the storage split, see the [Architecture Decision Records](Architecture-Decision-Records).
