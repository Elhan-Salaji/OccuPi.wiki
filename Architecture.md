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
    admin -->|"manage rooms and sensors"| frontend
    frontend -->|"REST + JWT"| backend
    frontend -->|"login"| ldap
    grafana -->|"analytics"| backend
```

A room gets a sensor. People walk in and out. The dashboard shows the current count and the history. An admin keeps the room list (name, building, floor, capacity) up to date and corrects a Pi that reports the wrong room. Login goes through Keycloak, which federates the existing HdM LDAP, so nobody manages a second set of credentials.

## Containers

```mermaid
flowchart LR
    subgraph edge["Edge (per room)"]
        radar["TI IWR6843AOP\nradar"]
        pi["Raspberry Pi\nPython sender"]
        radar -->|"serial UART"| pi
    end

    subgraph host["Server (Docker, docker/server)"]
        be["backend\nSpring Boot :8080"]
        fe["frontend\nNginx + SPA :3000"]
        kc["keycloak :8180"]
        influx[("influxdb :8181")]
        pg[("postgres :5432")]
        gf["grafana :3001"]
    end

    nginx["Host Nginx\nTLS :443"]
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
    gf -->|"FlightSQL"| influx
```

Both stacks build the backend and frontend from source; no registry sits in the path ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)). The data stores and Keycloak run upstream images at pinned versions. On the server the host Nginx terminates TLS and routes by path, and every container port binds to `127.0.0.1`. Grafana stays off the public route and is reached through an SSH tunnel. See [Deployment](Deployment) for the exact bindings.

## Components

### Backend

The backend cuts its packages by domain. Each feature package owns its ingestion, its persistence, and its read API, so a change to one domain stays in one directory (`backend/docs/decisions.md`, entry 1).

| Package | Responsibility |
| :--- | :--- |
| `feature/occupancy` | STOMP ingestion (`/app/data`), occupancy model and repository, latest-occupancy REST reads |
| `feature/metrics` | STOMP ingestion (`/app/metrics`), Pi-health persistence, admin metrics REST reads |
| `feature/sensor` | Sensor registry: claim, admin override, derived status, admin REST endpoints |
| `feature/room` | Room metadata CRUD in PostgreSQL via JPA, plus the startup room seeder |
| `feature/chart` | History and week-pattern series for the room detail view |
| `feature/forecast` | Predicts occupancy from weighted historical averages |
| `feature/authentication` | The `/api/auth/userinfo` endpoint |
| `security` | `SecurityConfig` (prod), `DevSecurityConfig` (dev), the Keycloak role converter |
| `config` | CORS, caching, WebSocket/STOMP, the InfluxDB client and last-cache init, the global exception handler |
| `common` | Shared helpers: `InfluxTime`, `TimeSlots` |

Two cross-feature edges survive on purpose. `InfluxLastCacheInitializer` in `config` imports the cache constants from both repositories because it creates both last caches at startup, and `security` knows the features' URL patterns because the authorization rules belong in one place. The only edge between features is `chart` calling `RoomService` for capacities and the room list.

### Edge (`raspberry/`)

| Module | Responsibility |
| :--- | :--- |
| `config.py` | Environment configuration plus `validate()`, which refuses to start without `ROOM_ID` and `SENSOR_ID` |
| `sensor/receiver.py` | Configures the radar from a chirp config and parses the binary TLV frame format |
| `sensor/metrics.py` | Tracks throughput, queue depth, and processing latency |
| `sender/processor.py` | Maps a parsed frame to the `SensorData` payload |
| `visualizer/visualizer.py` | Optional live matplotlib view of the point cloud, off by default |
| `main.py` | Bounded queue, background sender thread, auto-reconnect |

The radar runs Texas Instruments Overhead 3D People Tracking firmware. It emits a target list per frame, and the Pi reads the detected-track count from that list. The clustering happens on the sensor, so the Pi stays light: parse, count, send. Everything simulated lives in `docker/local/mock/` instead, which keeps `raspberry/` to what actually runs on hardware.

### Frontend (`frontend/src/`)

A React single-page app with four routes: `/login`, `/dashboard`, `/analytics`, and `/admin` (admin role only). `/rooms` redirects to `/analytics`. State lives in Zustand stores (`useAuthStore`, `useRoomStore`, `useDashboardStore`), an Axios client stamps the Keycloak JWT onto every request and redirects to `/login` on a `401`, and `useWebSocket` subscribes to `/topic/occupancy` for live counts. Recharts draws the history chart and the week-pattern heatmap.

## Architecture pattern and why

The backend follows a **layered architecture** inside a **package-by-feature** structure.

Layers run controller, then service, then repository. Controllers handle HTTP and STOMP. Services hold the logic. Repositories own data access. Each service has an interface plus an implementation (`RoomService` / `RoomServiceImpl`), so callers depend on the contract, not the class.

Package-by-feature groups code by what it does for the user, not by technical layer. The room feature keeps its controller, service, repository, entity, and DTOs in one package. Two reasons drove this:

1. A change to one feature touches one package. Adding the forecast feature did not edit the occupancy or room code.
2. The boundaries match the requirements. Someone reading the requirements can open the matching package and find the whole vertical slice.

The project reached that shape in two steps. The first version kept technical packages next to the feature ones: `database` held the persistence of both domains, `receiver` held STOMP ingestion, `provider` held the REST reads. Occupancy spread across four packages, and a new field in the Pi metrics touched three of them at once. Issue #307 moved ingestion, persistence, and reads of each domain into `feature/occupancy` and `feature/metrics`, and pulled the app-wide configuration out of the vague `app` package into `config` and `security`. Only packages moved; class names, REST paths, and STOMP destinations stayed the same.

## Component communication

Sensor data flows in over STOMP. The frontend reads over REST and receives live pushes over its own WebSocket. The two paths stay separate, which keeps the write side (high-frequency ingestion) from interfering with the read side (user requests).

### Ingestion: sensor to storage

```mermaid
sequenceDiagram
    participant Radar as mmWave radar
    participant Pi as Raspberry Pi
    participant R as Receiver (/app/data)
    participant Reg as SensorRegistryService
    participant Svc as SensorDataService
    participant Influx as InfluxDB
    participant UI as Browser (/topic/occupancy)

    Radar->>Pi: radar frame (serial)
    Pi->>Pi: parse TLV, read track count
    Pi->>R: STOMP SEND /app/data (SensorData JSON)
    R->>Svc: handle(SensorData)
    Svc->>Reg: resolve(sensorId, claimed roomId)
    Reg-->>Svc: effective room, or unresolved
    Svc->>Influx: write occupancy point (effective room)
    Svc->>UI: broadcast /topic/occupancy
```

The registry decides where a measurement lands. An admin override wins if one is set; otherwise the Pi's claim counts, provided a room with that id exists. A device whose claim matches no room is *unresolved*: the backend drops its points, counts the drops, and keeps the device visible in the admin panel with its `lastSeen`. Both the stored point and the broadcast carry the effective room, so a correction in the panel reaches the dashboard with the next message. The reasoning is in [ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override).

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

## Reading around InfluxDB's limits

Two constraints shape the read path, and both cost the team an outage before they were understood.

**The latest value per room** comes from InfluxDB's in-memory last value cache, which the backend creates at startup. A plain "newest row per room" scan over the parquet files once pinned the CPU of the single-core server and took the whole machine down, SSH included (#273). The scan survives as a short fallback (`occupancy.latest-fallback-days`, two days) for rooms the cache lost across an InfluxDB restart.

**Every client-controlled window is bounded.** InfluxDB 3 Core writes a new parquet file per table every ten minutes and never compacts them, then refuses a query that would open more files than `--query-file-limit` allows. Both stacks raise that limit to 10,000, and the backend caps history and forecast at 168 hours and the week pattern at 8 weeks. The two belong together: raise a window cap and you have to redo the file arithmetic (#294). The room-detail reads also sit behind short-lived Caffeine caches, since every viewer of a room gets the same series (#280).

## Modularization and dependencies

- Features depend on `config` for infrastructure and `common` for shared helpers. Between features, only `chart` reaches into `room`, through the `RoomService` interface.
- DTOs sit at the edges. The occupancy feature returns `OccupancyResponse`, never the internal `OccupancyData`, so the storage shape can change without breaking the API.
- Every environment-dependent value is a property with a local default, so switching deployment targets never edits code ([ADR 0001](Architecture-Decision-Records#adr-0001-configuration-through-environment-variables)).
- The frontend depends on the backend only through the REST contract. Swapping the storage engine behind a repository would not reach the client.

For the reasoning behind the stack and the storage split, see the [Architecture Decision Records](Architecture-Decision-Records).
