# API Reference

The backend exposes two interfaces: a REST API the frontend reads, and a STOMP-over-WebSocket endpoint the Raspberry Pi writes to. This page documents both, with the request and response shapes.

## Base URL and authentication

| Environment | Base URL |
| :--- | :--- |
| Production | `https://occupi.mi.hdm-stuttgart.de` |
| Local (backend direct) | `http://localhost:8080` |

In the **prod** profile every `/api/**` endpoint needs a valid Keycloak JWT in the `Authorization: Bearer <token>` header. Requests without a token, or with an invalid one, get `401`. Room create, update, and delete also need the `admin` realm role; a valid non-admin token gets `403`.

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

Request body for POST and PUT: [`RoomRequest`](#roomrequest). Responses: `200` with [`RoomResponse`](#roomresponse) (list or single), `201` on create, `204` on delete, `404` when the `roomId` does not exist.

### Occupancy

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/occupancy?roomId={id}` | authenticated | Latest occupancy for one room |
| GET | `/api/occupancy/all` | authenticated | Latest occupancy for every room |

Response `200`: [`OccupancyResponse`](#occupancyresponse) (single or array). A `roomId` with no data returns `404`.

### Forecast

| Method | Path | Auth | Description |
| :--- | :--- | :--- | :--- |
| GET | `/api/forecast?roomId={id}&forecastHours={n}` | authenticated | Predicted occupancy over the next `n` hours |

Response `200`: [`ForecastResponse`](#forecastresponse). `forecastHours=0` returns `400`. The forecast uses weighted historical averages, so `confidence` is low until several weeks of history exist.

### Status codes

| Code | Meaning |
| :--- | :--- |
| 200 | Success |
| 201 | Room created |
| 204 | Room deleted |
| 400 | Invalid parameter (for example `forecastHours=0`) |
| 401 | Missing or invalid token (prod) |
| 403 | Valid token without the required role |
| 404 | Unknown room or no data |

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

## WebSocket / STOMP

The Raspberry Pi streams occupancy to the backend over STOMP on a WebSocket. The flow is one-directional: the Pi sends, the backend stores, and no reply is expected.

### Endpoints

| Endpoint | Use |
| :--- | :--- |
| `/ws` | Raw WebSocket for native clients (the Pi, `stomp.py`, integration tests) |
| `/ws/occupancy` | SockJS endpoint for browser clients |

Allowed origins are `http://localhost:*` and `https://occupi.mi.hdm-stuttgart.de`. Behind the production Nginx the public path is `wss://occupi.mi.hdm-stuttgart.de/ws`.

### Broker prefixes

| Prefix | Purpose |
| :--- | :--- |
| `/app` | Application destinations routed to `@MessageMapping` handlers |
| `/topic`, `/queue` | In-memory simple broker (broadcast and point-to-point) |
| `/user` | Per-user destinations |

Heartbeats run at 25 seconds in each direction.

### Destinations

| Destination | Handler | Payload |
| :--- | :--- | :--- |
| `/app/data` | `Receiver` | [`SensorData`](#sensordata) |
| `/app/metrics` | `MetricsReceiver` | [`Metrics`](#metrics) |

#### SensorData
```json
{ "roomId": "room-01", "sensorId": "sensor-01", "count": 2, "confidence": 1.0, "timestamp": "2026-06-17T10:00:00.000Z" }
```
`timestamp` is ISO-8601 UTC and may be omitted; the backend then stamps `now()`. `confidence` is a placeholder of `1.0` today.

#### Metrics
```json
{ "sensorId": "sensor-01", "cpuPercentage": 12.4, "memoryPercentage": 38.0, "queueSize": 3, "sent": 1200, "dropped": 0, "avgProcessTime": 1.8, "timestamp": "2026-06-17T10:00:00Z" }
```
Pi health and throughput. The backend stores these; a read API for them is not built yet (see [Roadmap & Known Issues](Roadmap-and-Known-Issues)).

## OpenAPI

The backend generates an OpenAPI document with springdoc:

- `GET /v3/api-docs`: the spec as JSON
- `/swagger-ui.html`: the interactive UI

Both are served by the backend directly, so they are reachable in local development at `http://localhost:8080/swagger-ui.html`. The production Nginx proxies only `/api`, `/ws`, and `/auth`, so the Swagger UI is not exposed publicly.
