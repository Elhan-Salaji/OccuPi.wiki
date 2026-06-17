# Data Model

OccuPi keeps two kinds of data in two stores. Occupancy measurements stream in continuously and go to InfluxDB, a time-series database. Room metadata is small and relational and lives in PostgreSQL. Keycloak reuses the same PostgreSQL instance for its own database. The reasoning is in [ADR-0004](Architecture-Decision-Records#adr-0004-polyglot-persistence-influxdb-plus-postgresql).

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

`roomId` and `sensorId` are tags, so filtering and grouping by room or sensor is fast. The provider API reads the latest row per room from this measurement.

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

The backend writes these. A read API for them is not built yet; Grafana can query the measurement directly.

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

```mermaid
erDiagram
    ROOMS {
        text room_id PK
        text name
        text building
        int floor
        int capacity
    }
```

The `room_id` is the join key between worlds: the same value tags the InfluxDB `occupancy` rows. The dashboard reads room metadata from PostgreSQL and live counts from InfluxDB, then shows them together.

### Database `keycloak`

Keycloak owns and manages this database (users, sessions, the realm). The Postgres container creates it on first start from `docker/postgres/init/`. The application does not touch it directly.

## Privacy and GDPR

The model is built so that personal data never reaches storage.

- The radar produces a point cloud on the sensor. Clustering and counting happen there. Only a number leaves the edge.
- A stored measurement is a count, a room id, a sensor id, and a time. None of those identifies a person.
- No raw radar data, image, or audio is transmitted or stored.

This satisfies the GDPR requirement to hold no raw sensor data and no personally identifiable information. See the [Requirements](Requirements) page.
