# API

This page documents all interfaces used or exposed by the OccuPi system, including the communication between the Raspberry Pi and the backend.

---

## Raspberry Pi → Backend: STOMP Interface

The Raspberry Pi sends occupancy data to the Spring Boot backend via STOMP over WebSocket after each parsed mmWave frame.

### Connection

| Property | Value |
|---|---|
| Host | `BACKEND_HOST` (default: `localhost`) |
| Port | `BACKEND_PORT` (default: `8080`) |
| Endpoint | `/ws` |
| Protocol | STOMP over WebSocket |

### Destination
/app/data

### OccupancyData Payload

```json
{
  "roomId":     "room-01",
  "sensorId":   "sensor-01",
  "count":      2,
  "confidence": 1.0,
  "timestamp":  "2026-05-13T10:00:00.000Z"
}
```

### Field Description

| Field | Type | Description |
|---|---|---|
| roomId | string | Identifier of the room |
| sensorId | string | Identifier of the sensor |
| count | int | Number of detected persons |
| confidence | float | Detection confidence (placeholder: 1.0) |
| timestamp | string | UTC timestamp in ISO 8601 format |

### Notes

- Data flow is one-directional: Raspberry Pi sends only, no response expected.
- Configuration is done via environment variables (see `config.py`).

### Reconnect Behavior

| Property | Value |
|---|---|
| Reconnect delay | `WS_RECONNECT_DELAY` (default: 5s) |
| Max retries | `WS_MAX_RETRIES` (default: 0 = infinite) |
| Queue full strategy | Oldest frame dropped, new frame enqueued |

---

## Backend REST API

> To be documented by the backend team.

---

## Frontend API

> To be documented by the frontend team.