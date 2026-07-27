# Concurrency

OccuPi runs concurrent work in two places: the Raspberry Pi, which reads the sensor and sends to the backend on separate threads, and the backend, which serves many clients while ingesting a stream. This page describes the threads, the shared state, and the risks the design guards against.

## Raspberry Pi

The Pi separates reading from sending so a slow or dropped network connection never stalls the sensor loop.

```mermaid
flowchart LR
    sensor["Sensor loop\n(main thread)"] -->|"put_nowait"| Q[("bounded queue\nmax 100")]
    Q -->|"get(timeout=1)"| sender["Sender thread\n(daemon)"]
    sender -->|"STOMP send"| be["Backend /ws"]
    metrics["Metrics monitor\n(daemon)"] -.->|"snapshot every 10s"| Q
    metrics -.->|"/app/metrics"| be
```

- **Sensor loop** (main thread) reads frames, hands each one to the queue with `put_nowait`, and optionally redraws the visualizer on a throttle.
- **Sender thread** (daemon) takes frames off the queue with a one-second timeout, maps them to `SensorData`, and sends over STOMP. It owns the connection and reconnects on failure.
- **Metrics monitor** (daemon) snapshots queue depth, throughput, CPU, and memory on an interval and pushes each snapshot over the same STOMP link.

The queue (`queue.Queue`, max size 100) is the only shared state, and it is thread-safe by construction. The producer never blocks on a full queue: `enqueue_frame` drops the oldest frame, enqueues the new one, and logs the drop. Fresh counts matter more than old ones, so backpressure sheds the stale data on purpose.

The sender reconnects with a fixed delay and an optional retry cap (zero means retry forever). STOMP heartbeats run at 25 seconds in each direction, so a dead connection surfaces quickly rather than hanging. A metrics snapshot taken while the link is down is skipped rather than queued, since stale health data helps nobody.

Before any of this starts, `config.validate()` aborts the process when `ROOM_ID` or `SENSOR_ID` is missing. A Pi with a silent default id would feed a phantom room, which is the failure the sensor registry exists to catch.

## Backend

- **HTTP requests.** The servlet container runs each request on a worker thread from its pool, so dashboard reads run in parallel. The read path (REST) and the write path (STOMP ingestion) are independent, so a burst of sensor traffic does not block user requests.
- **STOMP broker.** The in-memory simple broker uses a single-thread `ThreadPoolTaskScheduler` for heartbeats. Incoming messages route to `@MessageMapping` handlers (`Receiver`, `MetricsReceiver`), and each occupancy message is broadcast to `/topic/occupancy` for the browsers.
- **Storage.** Occupancy and metrics points reach InfluxDB through the write buffer below. Room metadata and registry writes go through JPA to PostgreSQL.

### The write buffer

Ingestion never writes to InfluxDB on the calling thread. `OccupancyService.recordOccupancy` drops the point into a `ConcurrentLinkedQueue` and returns, and a scheduled task drains that queue every second (`occupancy.flush-interval-ms`) in batches of at most 500 points.

```mermaid
flowchart LR
    stomp["STOMP handler threads\n(many)"] -->|"offer"| buf[("ConcurrentLinkedQueue\nwrite buffer")]
    buf -->|"drain every 1s\nbatches of 500"| flush["@Scheduled flushBuffer"]
    flush --> influx[("InfluxDB")]
    shut["@PreDestroy"] -.->|"final drain"| flush
```

One write per incoming message cannot keep up once many rooms report at once, so the cheap in-memory hand-off is decoupled from the batched write. A failing batch does not lose the rest: the flush retries each point individually, and it never throws, so one invalid point cannot stop the loop. `@PreDestroy` drains whatever is left on a graceful shutdown.

### Registry state

`SensorRegistryServiceImpl` sits on the hot path, one lookup per message per Pi, and keeps four pieces of shared state, all lock-free:

| State | Type | Purpose |
| :--- | :--- | :--- |
| Resolved assignments | Caffeine cache | One lookup per message; the entry remembers the claim it was computed for, so a Pi restart with the same claim never touches PostgreSQL |
| `pendingSeen` | `ConcurrentHashMap` | Buffered `lastSeen` timestamps, flushed on a schedule (default every 60 s) |
| `drops` | `ConcurrentHashMap` of `AtomicLong` | Points discarded per unresolved device, with the window start |
| `lastWarnAt` | `ConcurrentHashMap` | Rate-limits the warning log to one per device per minute |

Unresolved devices are never cached. That keeps the error case cheap (one lookup per second per misconfigured Pi) and lets it heal by itself: the moment the room exists or an admin assigns one, the next message resolves. The cost is a documented backstop, since deleting a room can leave a resolved entry stale for at most the cache TTL (`OCCUPI_SENSOR_CACHE_TTL_SECONDS`, default 60).

The `lastSeen` flush uses the same reasoning as the occupancy buffer: at one message per second per Pi, writing a timestamp per message would hammer PostgreSQL for no benefit. A failed flush stays local, and the next one carries the newer timestamp anyway.

### Read caches

The room-detail reads sit behind Caffeine caches with per-endpoint TTLs: history 60 s, forecast 600 s, week pattern 1800 s, bounded at 2000 entries. Every viewer of a room gets an identical series, so repeated and concurrent requests collapse onto one query and stay off the CPU-capped InfluxDB (#280).

## Shared state and risks

| Risk | Where | Mitigation |
| :--- | :--- | :--- |
| Race on the frame queue | Pi producer vs sender thread | `queue.Queue` is thread-safe; no manual locking |
| Memory growth under backpressure | Pi queue | Bounded at 100 frames; oldest dropped when full |
| Lost update | Occupancy data | Append-only time series, no read-modify-write, so no update to lose |
| Lost update | Room metadata (Postgres) | Admin edits are rare; last write wins, which is acceptable for static metadata |
| Points lost on shutdown | Backend write buffer | `@PreDestroy` drains the queue before the context closes |
| One bad point blocking the batch | Backend write buffer | A failed batch is retried point by point, and the flush never throws |
| Stale room assignment | Registry cache | TTL as a backstop plus explicit invalidation on an admin change; unresolved devices are never cached |
| Log flooding from a misconfigured Pi | Registry warnings | `lastWarnAt` limits the warning to one per device per minute |
| Deadlock | Pi sender | Non-blocking `put_nowait`, bounded `get` timeout, reconnect loop with a retry cap |
| Connection stall | Pi to backend | 25-second heartbeats detect a dead link; the sender reconnects |
| Ingestion outage cascading | Registry lookups during ingestion | A registry failure drops the single message instead of killing the STOMP session |
| Concurrent chart reads hitting InfluxDB | Many viewers of one room | Short-lived result caches keep repeated reads off the CPU-capped InfluxDB (#280) |
| Silent data loss | Backend STOMP converter | Open issue: a malformed payload returns `null` and is dropped without a log line |

## Logging and observability

The Pi logs each connection event, every dropped frame, and a periodic metrics snapshot (CPU, memory, queue size, sent, dropped, average processing time). Those snapshots also go to the backend over `/app/metrics`, where the admin panel reads them through `/api/metrics`, so throughput is visible centrally. The one gap is the backend converter dropping bad messages quietly, which is tracked on [Roadmap & Known Issues](Roadmap-and-Known-Issues).

## Open items

- The `/ws` ingestion endpoint is unauthenticated, since the Pi holds no token today. Charset validation on the ids and a cap on auto-registration limit the damage; per-device credentials are #251.
- The STOMP converter should log a discarded payload instead of dropping it silently, so a bad frame is diagnosable.
- Inbound STOMP messages are not rate-limited (#252).
