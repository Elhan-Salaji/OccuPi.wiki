# API Reference

The backend exposes two interfaces: a REST API the frontend reads, and a STOMP-over-WebSocket endpoint the Raspberry Pi writes to. This page documents both, with the request and response shapes.

## Synchronous reads, asynchronous writes

The two interfaces are split by who drives them and how much they can be made to wait.

**REST is synchronous.** A user clicks, the browser asks, the backend answers within the request. Nobody wants a dashboard that returns "accepted, check back later", so every read blocks until it has its data. The cost of that choice is bounded elsewhere: the latest values come from an in-memory cache, the room-detail series sit behind short-lived result caches, and every client-controlled window has a hard cap. A read that would take long enough to matter is rejected with a `400` instead.

**Ingestion is asynchronous, twice over.** The Pi sends and expects no reply; STOMP carries the message and the sender moves on to the next frame. On the backend, the handler thread does not write to InfluxDB either. It resolves the room, hands the point to an in-memory queue, and returns. A scheduled task drains that queue every second in batches of up to 500 points.

That second hop is what keeps the two paths from interfering. A single database write per incoming message cannot keep up once many rooms report at once, and a slow write would otherwise back up into the STOMP threads and from there into the whole application. Buffering makes ingestion cost an enqueue, so a burst of sensor traffic never lands on a user's request. The trade-off is a delay of up to a second before a measurement is queryable, and a crash without a graceful shutdown loses whatever is still buffered. For a headcount sampled every second, both are acceptable; for billing data they would not be. [Concurrency](Concurrency) has the threading detail.

The live dashboard bridges the two: after the write is queued, the backend broadcasts the measurement to `/topic/occupancy`, so browsers see the new count without polling.

## Base URL and authentication

| Environment | Base URL |
| :--- | :--- |
| Production | `https://occupi.mi.hdm-stuttgart.de` |
| Local (backend direct) | `http://localhost:8080` |

In the **prod** profile every `/api/**` endpoint needs a valid Keycloak JWT in the `Authorization: Bearer <token>` header. Requests without a token, or with an invalid one, get `401`. Room and sensor mutations plus the whole metrics controller also need the `admin` realm role; a valid non-admin token gets `403`. Those rules are enforced twice, at the URL level in `SecurityConfig` and through `@PreAuthorize` on the controller.

In the **dev** profile the API is open, so local development needs no token. See [Architecture](Architecture) for the login flow and [Deployment](Deployment) for the profiles.

## REST endpoints

### Authentication

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/auth/userinfo` | authenticated | Returns the caller's identity from their JWT |

Response `200`: [`UserInfoResponse`](#userinforesponse).

### Rooms

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/rooms` | authenticated | List all rooms |
| GET | `/api/rooms/{id}` | authenticated | Get one room by `roomId` |
| POST | `/api/rooms` | admin | Create a room |
| PUT | `/api/rooms/{id}` | admin | Update a room |
| DELETE | `/api/rooms/{id}` | admin | Delete a room |

Request body for POST and PUT: [`RoomRequest`](#roomrequest). Responses: `200` with [`RoomResponse`](#roomresponse) (list or single), `201` on create, `204` on delete, `404` when the `roomId` does not exist, `409` when the room already exists or when it still has sensors assigned (the response names them).

### Occupancy

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/occupancy?roomId={id}` | authenticated | Latest occupancy for one room |
| GET | `/api/occupancy/all` | authenticated | Latest occupancy for every room |

Response `200`: [`OccupancyResponse`](#occupancyresponse) (single or array). A `roomId` with no data returns `404`. Both reads come from InfluxDB's last value cache with a short bounded fallback scan.

### Charts

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/occupancy/history?roomId={id}&hours={n}` | authenticated | Occupancy series over the last `n` hours (default 24) |
| GET | `/api/occupancy/weekpattern?roomId={id}&weeks={n}` | authenticated | Average weekly pattern over `n` weeks (default 8) |

Responses `200`: [`HistoryResponse`](#historyresponse) and [`WeekPatternResponse`](#weekpatternresponse). A blank `roomId`, `hours <= 0`, or `weeks <= 0` returns `400`. So does exceeding the upper bound: `hours` may not go past 168 and `weeks` not past 8, because a wider read exceeds InfluxDB's parquet file limit. Both caps are properties (`chart.history.max-hours`, `chart.weekpattern.max-weeks`). Results are cached briefly, since every viewer of a room gets the same series.

Points sit on a regular slot grid, and a slot with no readings is emitted with `count: null`. An empty slot is therefore distinguishable from a real `count: 0`, which lets the chart draw a continuous time axis instead of collapsing gaps into time jumps.

### Forecast

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/forecast?roomId={id}&forecastHours={n}` | authenticated | Predicted occupancy over the next `n` hours (default 2) |

Response `200`: [`ForecastResponse`](#forecastresponse). `forecastHours=0` returns `400`, and so does a value above 168 (`forecast.max-hours`). The forecast uses weighted historical averages, so `confidence` is low until several weeks of history exist.

### Sensors (registry)

The admin panel's correction path for a Pi that claims the wrong room.

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/sensors` | authenticated | Every device that has ever reported, with claim, effective room, and status |
| PUT | `/api/sensors/{id}` | admin | Rename a device (display name only) |
| PUT | `/api/sensors/{id}/assignment` | admin | Assign a room, setting the override |
| DELETE | `/api/sensors/{id}/assignment` | admin | Clear the override, so the claim counts again |
| DELETE | `/api/sensors/{id}` | admin | Remove the registry entry |

Response `200`: [`SensorResponse`](#sensorresponse). An unknown `sensorId` returns `404`; assigning a room that does not exist returns `404` for the room.

### Metrics (admin)

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/metrics` | admin | Latest health snapshot per sensor |
| GET | `/api/metrics/{sensorId}` | admin | Latest snapshot for one sensor |
| GET | `/api/metrics/{sensorId}/history?since={instant}` | admin | Snapshots since an ISO-8601 UTC instant |

Response `200`: [`MetricsResponse`](#metricsresponse) (single or array). A blank `sensorId` or an unparseable `since` returns `400`. `since` reaches at most `metrics.history-max-days` (default 7) back; older values are clamped rather than rejected.

### Status codes

| Code | Meaning |
| :--- | :--- |
| 200 | Success |
| 201 | Room created |
| 204 | Deleted |
| 400 | Invalid parameter (for example `forecastHours=0`, an unparseable `since`) |
| 401 | Missing or invalid token (prod) |
| 403 | Valid token without the required role |
| 404 | Unknown room, unknown sensor, or no data |
| 409 | Room already exists, or it still has sensors assigned |

`GlobalExceptionHandler` turns an `IllegalArgumentException` and a failed bean validation into a `400` with a JSON body naming the problem, instead of a `500`.

## DTO schemas

#### UserInfoResponse
```json
{ "username": "es171", "email": "es171@hdm-stuttgart.de", "roles": ["user", "admin"] }
```
`email` may be null if the token omits the claim.

#### RoomRequest
```json
{ "roomId": "room-101", "name": "Seminarraum 136", "building": "I-Bau", "floor": 1, "capacity": 40 }
```
On update, the path `{id}` identifies the room; `roomId` in the body applies on create.

#### RoomResponse
```json
{ "roomId": "room-101", "name": "Seminarraum 136", "building": "I-Bau", "floor": 1, "capacity": 40 }
```

#### OccupancyResponse
```json
{ "roomId": "room-101", "count": 12, "confidence": 1.0, "timestamp": "2026-06-17T10:00:00Z" }
```
Deliberately decoupled from the internal storage model; it never exposes the sensor id.

#### HistoryResponse
```json
{
  "roomId": "room-101",
  "points": [ { "time": "2026-06-17T10:00:00Z", "count": 12, "confidence": 1.0 },
              { "time": "2026-06-17T10:15:00Z", "count": null, "confidence": 0.0 } ],
  "start": "2026-06-16T10:00:00Z",
  "end": "2026-06-17T10:00:00Z"
}
```
A `count` of `null` marks a slot with no readings, which is not the same as a measured zero.

#### WeekPatternResponse
```json
{
  "roomId": "room-101",
  "weeks": 8,
  "pattern": [ { "dayOfWeek": "MONDAY", "hour": 10, "avgOccupancy": 18.4, "avgRate": 0.46 } ],
  "peakTime": { "dayOfWeek": "WEDNESDAY", "hour": 11, "avgRate": 0.82 },
  "quietTime": { "dayOfWeek": "FRIDAY", "hour": 16, "avgRate": 0.05 }
}
```
`avgRate` is `avgOccupancy / capacity`, and `0.0` when the room capacity is unknown. `quietTime` looks only at business hours (08:00 to 18:00). Both extremes are `null` when there is no data.

#### ForecastResponse
```json
{
  "roomId": "room-101",
  "forecastHours": 2,
  "forecast": [ { "time": "2026-06-17T11:00:00Z", "predictedCount": 8.0 } ],
  "confidence": 0.75,
  "generatedAt": "2026-06-17T10:00:00Z"
}
```
`confidence` is the coverage ratio in `[0.0, 1.0]`; `1.0` means the full historical window held data.

#### SensorResponse
```json
{
  "sensorId": "pi-bibliothek",
  "name": "Bibliothek EG",
  "claimedRoomId": "137",
  "effectiveRoomId": "137",
  "status": "CLAIMED",
  "createdAt": "2026-06-01T08:00:00Z",
  "lastSeenAt": "2026-06-17T10:00:00Z",
  "droppedCount": null,
  "droppedSince": null
}
```
`status` is `CLAIMED`, `OVERRIDDEN`, or `UNRESOLVED`, derived on read and never stored. `effectiveRoomId` is null while unresolved, and `droppedCount` then counts the points thrown away.

#### MetricsResponse
```json
{ "sensorId": "pi-bibliothek", "cpuPercentage": 12.4, "memoryPercentage": 38.0,
  "queueSize": 3, "sent": 1200, "dropped": 0, "avgProcessTime": 1.8,
  "timestamp": "2026-06-17T10:00:00Z" }
```

## WebSocket / STOMP

The Raspberry Pi streams occupancy to the backend over STOMP on a WebSocket, and the browser subscribes to a broadcast topic for live counts.

### Endpoints

| Endpoint | Use |
| :--- | :--- |
| `/ws` | Raw WebSocket for native clients (the Pi, the mock fleet, `stomp.py`, integration tests) |
| `/ws/occupancy` | SockJS endpoint for browser clients |

Allowed origins come from one property (`CORS_ALLOWED_ORIGINS`) shared by the HTTP CORS config and the WebSocket handshake, defaulting to `http://localhost:*` plus the production domain. Behind the production Nginx the public path is `wss://occupi.mi.hdm-stuttgart.de/ws`.

Both endpoints are `permitAll` even in the prod profile, because the Pi holds no token. Ingest ids are validated against `[A-Za-z0-9._-]{1,64}` and auto-registration is capped, but real device authentication is still open (#251).

### Broker prefixes

| Prefix | Purpose |
| :--- | :--- |
| `/app` | Application destinations routed to `@MessageMapping` handlers |
| `/topic`, `/queue` | In-memory simple broker (broadcast and point-to-point) |
| `/user` | Per-user destinations |

Heartbeats run at 25 seconds in each direction.

### Destinations

| Destination | Direction | Handler | Payload |
| :--- | :--- | :--- | :--- |
| `/app/data` | Pi to backend | `Receiver` | [`SensorData`](#sensordata) |
| `/app/metrics` | Pi to backend | `MetricsReceiver` | [`Metrics`](#metrics) |
| `/topic/occupancy` | Backend to browser | broadcast | [`OccupancyResponse`](#occupancyresponse) |

#### SensorData
```json
{ "roomId": "137", "sensorId": "pi-bibliothek", "count": 2, "confidence": 1.0, "timestamp": "2026-06-17T10:00:00.000Z" }
```
`timestamp` is ISO-8601 UTC and may be omitted; the backend then stamps `now()`. `confidence` is a placeholder of `1.0` today. The `roomId` here is a *claim*: the registry resolves it, and the stored point plus the broadcast carry the effective room, which may differ when an admin override applies.

#### Metrics
```json
{ "sensorId": "pi-bibliothek", "cpuPercentage": 12.4, "memoryPercentage": 38.0, "queueSize": 3, "sent": 1200, "dropped": 0, "avgProcessTime": 1.8, "timestamp": "2026-06-17T10:00:00Z" }
```
Pi health and throughput, read back through `/api/metrics`.

## OpenAPI

The backend generates an OpenAPI document with springdoc:

- `GET /v3/api-docs`: the spec as JSON
- `/swagger-ui.html`: the interactive UI

Both are served by the backend directly and are `permitAll`, so they are reachable in local development at `http://localhost:8080/swagger-ui.html`. The production Nginx proxies only `/api`, `/ws`, and `/auth`, so the Swagger UI is not exposed publicly today. Removing the endpoints from the prod profile outright is tracked in #258.
