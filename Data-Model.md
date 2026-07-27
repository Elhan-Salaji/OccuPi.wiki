# Data Model

OccuPi keeps two kinds of data in two stores. Occupancy measurements stream in continuously and go to InfluxDB, a time-series database. Room metadata and the sensor registry are small and relational and live in PostgreSQL. Keycloak reuses the same PostgreSQL instance for its own database. The reasoning is in the [polyglot persistence decision](Architecture-Decision-Records#polyglot-persistence-influxdb-plus-postgresql).

## InfluxDB (time series)

Database: `occupi`. Two measurements.

### `occupancy`

Each row is one anonymized headcount from a sensor.

| Column | Kind | Type | Meaning |
| :--- | :--- | :--- | :--- |
| `roomId` | tag | string | Room the measurement belongs to (indexed) |
| `sensorId` | tag | string | Sensor that produced it (indexed) |
| `count` | field | int | Detected headcount |
| `confidence` | field | double | Confidence in `[0.0, 1.0]` (placeholder `1.0` today) |
| `time` | timestamp | nanoseconds | When the measurement was captured |

`roomId` and `sensorId` are tags, so filtering and grouping by room or sensor is fast. The `roomId` written here is the *effective* room from the sensor registry, not the raw claim from the Pi, so a corrected assignment lands in the right place from that message on.

A note from experience: InfluxDB 3 returns `time` as a `BigInteger` of nanoseconds, not an `Instant`. The backend converts it through `InfluxTime.toInstant(...)`. A missing conversion was a real bug, now covered by an integration test.

### `metrics`

Pi health and throughput, one row per snapshot.

| Column | Kind | Type | Meaning |
| :--- | :--- | :--- | :--- |
| `sensorId` | tag | string | Sensor the metrics came from |
| `cpuPercentage` | field | double | Pi CPU load |
| `memoryPercentage` | field | double | Pi memory use |
| `queueSize` | field | int | Pending frames in the send queue |
| `sent` | field | int | Frames sent since start |
| `dropped` | field | int | Frames dropped under backpressure |
| `avgProcessTime` | field | float | Average per-frame processing time (ms) |
| `time` | timestamp | nanoseconds | Snapshot time |

The admin panel reads these through `/api/metrics`; Grafana can query the measurement directly.

### Last value caches

The backend creates two in-memory last value caches at startup, `occupancy_latest_by_room` and the metrics equivalent. Every "latest per room" or "latest per sensor" read hits the cache first and falls back to a short bounded scan (two days) for entries the cache lost across an InfluxDB restart. An unbounded scan over the parquet files once pinned the server CPU and took the machine down (#273), so the cache is a correctness measure, not an optimization.

InfluxDB 3 Core writes a new parquet file per table every ten minutes and never compacts them, and it refuses queries that would open more files than `--query-file-limit` allows. Both stacks run with `--query-file-limit 10000`, and the backend bounds every client-controlled window: history and forecast to 168 hours, the week pattern to 8 weeks. Widening a window means redoing that file arithmetic (#294).

## PostgreSQL (relational)

One PostgreSQL 16 instance hosts two databases.

### Database `occupi`, table `rooms`

| Column | Type | Constraints | Meaning |
| :--- | :--- | :--- | :--- |
| `room_id` | text | primary key, not updatable | Stable room id, matches the sensor's `roomId` |
| `name` | text | not null | Human-readable name (for example "Seminarraum 136") |
| `building` | text | | Building |
| `floor` | int | | Floor |
| `capacity` | int | | Maximum number of people |

### Database `occupi`, table `sensors`

The registry of every Raspberry Pi that has ever reported. It exists so a device with a wrong room claim stays visible and correctable instead of failing silently ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)).

| Column | Type | Constraints | Meaning |
| :--- | :--- | :--- | :--- |
| `sensor_id` | text | primary key, not updatable | Stable device identity (`SENSOR_ID` in the Pi's `.env`) |
| `claimed_room_id` | text | | Last room id the device claimed; a plain string, because a claim may name a room that does not exist |
| `override_room_id` | text | FK to `rooms.room_id`, RESTRICT | Admin correction; a room with overrides pointing at it cannot be deleted |
| `claimed_at_override` | text | | The claim that was current when the override was set; a different claim voids it |
| `name` | text | | Optional display name for the admin panel |
| `created_at` | timestamp | not null, not updatable | First contact |
| `last_seen_at` | timestamp | | Last message, occupancy or metrics |

```mermaid
erDiagram
    ROOMS {
        text room_id PK
        text name
        text building
        int floor
        int capacity
    }
    SENSORS {
        text sensor_id PK
        text claimed_room_id
        text override_room_id FK
        text claimed_at_override
        text name
        timestamp created_at
        timestamp last_seen_at
    }
    ROOMS ||--o{ SENSORS : "override assignment"
```

The sensor's assignment **status** is never stored. `SensorStatus` is computed on read from the claim, the override, and the existing rooms: `CLAIMED` when the claimed room exists, `OVERRIDDEN` when an admin correction applies, and `UNRESOLVED` when neither resolves. Points from an unresolved device are dropped and counted rather than written.

The `room_id` is the join key between the two worlds: the same value tags the InfluxDB `occupancy` rows. The dashboard reads room metadata from PostgreSQL and live counts from InfluxDB, then shows them together.

### Database `keycloak`

Keycloak owns and manages this database (users, sessions, the realm). The Postgres container creates it on first start from `docker/shared/postgres-init/01-create-keycloak-db.sql`, which both stacks mount. The application does not touch it directly.

## Schema management

Hibernate creates and updates both tables through JPA `ddl-auto=update`. There is no migration tool yet; switching to `validate` in production and introducing Flyway is tracked in #261.

## Privacy and GDPR

The stored model holds a count, a room id, a sensor id, and a time. None of it identifies a person, because the radar's point cloud never leaves the sensor and no image or audio is ever transmitted or stored. The full account is on the [Privacy & GDPR](Privacy-and-GDPR) page.
