# Requirements

The requirements that scoped OccuPi, grouped into functional, technical, and non-functional. The [traceability](#traceability) table at the end links each area to the milestone that delivered it. Where the build diverged from the original spec, the [realization notes](#realization-notes) say so.

## Functional requirements

- The system detects the number of people present in a room.
- The Raspberry Pi reads the sensor's detected-target data per frame and derives a current person count.
- The Raspberry Pi sends the current count to the backend continuously.
- The backend stores every occupancy measurement with a timestamp for time-series analysis.
- The frontend shows the current room occupancy, its history, and a weekly pattern.
- The Raspberry Pi buffers measurements locally while the backend is unreachable and resumes sending once the connection returns.
- An admin manages rooms (name, building, floor, capacity) through the web app.
- An admin sees every sensor that has reported, including one whose room id matches no room, and can correct its assignment.
- The system supports many rooms, each identified by a stable room id.

## Technical requirements

- A Raspberry Pi acts as the edge computing device for each room.
- Each room carries a TI IWR6843AOPEVM mmWave radar sensor.
- The Pi processes sensor data locally in Python and sends only a numeric result.
- Only anonymized numeric occupancy data (count, timestamp, room id, sensor id) crosses the network. Raw radar data stays on the edge.
- The backend runs on Spring Boot (Java) and exposes a REST API.
- The frontend reads occupancy through the backend API and shows live status and history.
- Production traffic is encrypted (HTTPS, and WSS for the WebSocket).
- The system complies with GDPR: it stores no raw sensor data and no personally identifiable information.
- All source code is versioned on GitHub.
- The architecture stays modular so more rooms and sensors can join later.

## Non-functional requirements

- **Maintainability.** The architecture stays readable and extensible over the project's life. Feature packages and service interfaces keep changes local.
- **Usability.** The dashboard is clear enough to read at a glance, with no training needed.
- **Performance.** The dashboard reflects a new measurement within a few seconds of it reaching the backend. Ingestion keeps up with the sensor's frame rate without blocking reads.
- **Privacy by design.** Anonymization happens at the edge, before anything leaves the sensor.
- **Reproducibility.** A fresh clone reaches a running system with live data in three commands, without hardware.

## Traceability

Each requirement area maps to the milestone that delivered it. Counts reflect the open issues in that milestone.

| Requirement area | Milestone | Status |
| :--- | :--- | :--- |
| Sensor parsing and edge processing | Raspberry Pi: Sensor Validation | Done; physical calibration of a real room remains (#108) |
| Occupancy ingestion (STOMP) | Backend: Core Implementation | Done |
| Room-to-sensor assignment and correction | Backend: Core Implementation | Done (#310, #311) |
| Time-series storage (InfluxDB) | Backend: Core Implementation | Done |
| Occupancy, chart, and forecast REST APIs | Backend: Core Implementation | Done |
| Room metadata CRUD | Backend: Core Implementation | Done |
| Authentication (Keycloak + LDAP) | Backend: Core Implementation | Done |
| Frontend dashboard, analytics, admin panel | Frontend: Core Pages | Done; two refinements open |
| Analytics and Grafana | Frontend: Analytics & Advanced | In progress, 12 open |
| Real-time data buffering on the Pi | Raspberry Pi: Sensor Validation | Done (bounded queue with reconnect) |
| Production deployment, TLS, auto-deploy | System Integration & Go-Live | Live, milestone closed |
| One-command local stack | Backend: Core Implementation | Done (#313, #314, #318) |
| Security hardening | Security Hardening | In progress, 17 open |
| Documentation | Dokumentation | In progress, 3 open |

The [Roadmap & Known Issues](Roadmap-and-Known-Issues) page tracks what remains.

## Realization notes

Three requirements changed shape during the build.

- **People detection.** The original spec named DBSCAN clustering with scikit-learn on the Pi. The TI sensor runs people-tracking firmware that already produces a target list, so the Pi reads the detected-track count from that list instead of clustering a raw point cloud. The result is the same anonymized count with less compute on the edge. The Pi's runtime dependencies are `pyserial`, `stomp.py`, and `psutil` only.
- **Room scope.** The system started aimed at one room. Every layer keys on a `roomId`, so multi-room support fell out for free, and the room metadata API manages an arbitrary set of rooms.
- **Room assignment.** The first design had the Pi report its room id and the backend trust it. A typo then wrote data under a tag no room matched, and the dashboard stayed silently empty. The room id became a claim that the sensor registry resolves, with an admin override as the correction path ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)). The normal case stayed click-free.

One requirement was dropped: the option of a second sensor per room for accuracy. The overhead mounting made a single sensor sufficient for the rooms in scope, and the current model ties one Pi to one radar to one room. A larger room still needs a second Pi rather than a second radar on the same one.
