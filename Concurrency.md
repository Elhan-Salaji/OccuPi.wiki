# Concurrency

OccuPi runs concurrent work in two places: the Raspberry Pi, which reads the sensor and sends to the backend on separate threads, and the backend, which serves many clients while ingesting a stream. This page describes the threads, the shared state, and the risks the design guards against.

## Raspberry Pi

The Pi separates reading from sending so a slow or dropped network connection never stalls the sensor loop.

```mermaid
flowchart LR
    sensor["Sensor loop\n(main thread)"] -->|"put_nowait"| Q[("bounded queue\nmax 100")]
    Q -->|"get"| sender["Sender thread\n(daemon)"]
    sender -->|"STOMP send"| be["Backend /ws"]
    metrics["Metrics thread\n(daemon)"] -.->|"snapshot every 10s"| Q
```

- **Sensor loop** (main thread) reads frames and hands each one to a queue with `put_nowait`.
- **Sender thread** (daemon) takes frames off the queue, maps them to `SensorData`, and sends over STOMP. It owns the connection and reconnects on failure.
- **Metrics thread** (daemon) snapshots queue depth, throughput, and latency on an interval.

The queue (`queue.Queue`, max size 100) is the only shared state, and it is thread-safe by construction. The producer never blocks on a full queue: `enqueue_frame` drops the oldest frame, enqueues the new one, and records a drop. Fresh counts matter more than old ones, so backpressure sheds the stale data on purpose.

The sender reconnects with a fixed delay and an optional retry cap (zero means retry forever). STOMP heartbeats run at 25 seconds in each direction, so a dead connection surfaces quickly rather than hanging.

## Backend

- **HTTP requests.** The servlet container runs each request on a worker thread from its pool, so dashboard reads run in parallel. The read path (REST) and the write path (STOMP ingestion) are independent, so a burst of sensor traffic does not block user requests.
- **STOMP broker.** The in-memory simple broker uses a single-thread `ThreadPoolTaskScheduler` for heartbeats. Incoming messages route to `@MessageMapping` handlers (`Receiver`, `MetricsReceiver`).
- **Storage.** Occupancy writes append to InfluxDB. Room metadata writes go through JPA to PostgreSQL.

## Shared state and risks

| Risk | Where | Mitigation |
| :--- | :--- | :--- |
| Race on the frame queue | Pi producer vs sender thread | `queue.Queue` is thread-safe; no manual locking |
| Memory growth under backpressure | Pi queue | Bounded at 100 frames; oldest dropped when full |
| Lost update | Occupancy data | Append-only time series, no read-modify-write, so no update to lose |
| Lost update | Room metadata (Postgres) | Admin edits are rare; last write wins, which is acceptable for static metadata |
| Deadlock | Pi sender | Non-blocking `put_nowait`, bounded `get` timeout, reconnect loop with a retry cap |
| Connection stall | Pi to backend | 25-second heartbeats detect a dead link; the sender reconnects |
| Silent data loss | Backend STOMP converter | Open issue: a malformed payload returns `null` and is dropped without a log line |

## Logging and observability

The Pi logs each connection event, every dropped frame, and a periodic metrics snapshot (CPU, memory, queue size, sent, dropped, average processing time). Those snapshots also go to the backend over `/app/metrics`, so throughput is visible centrally. The one gap is the backend converter dropping bad messages quietly, which is tracked on [Roadmap & Known Issues](Roadmap-and-Known-Issues).

## Open items

- The `/ws` ingestion endpoint is unauthenticated, since the Pi holds no token today. Securing it (a Pi token) is a planned hardening step.
- The STOMP converter should log a discarded payload instead of dropping it silently, so a bad frame is diagnosable.
