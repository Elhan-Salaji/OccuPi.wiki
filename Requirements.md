# Requirements

The requirements that scoped OccuPi. The [traceability](#traceability) section maps each area to the milestone that delivered it, and the [realization notes](#realization-notes) record where the build diverged from the original specification.

## Functional Requirements

### Occupancy Capture and Transmission

* The system shall detect the number of people present in a room.
* The Raspberry Pi shall derive a person count from the sensor's detected-target data per frame.
* The Raspberry Pi shall transmit the current count to the backend continuously.
* The Raspberry Pi shall buffer measurements locally while the backend is unreachable and resume sending once the connection returns.
* The Raspberry Pi shall report its own health data (CPU, memory, queue depth, throughput).
* The backend shall store every occupancy measurement with a timestamp for time-series analysis.
* The system shall support many rooms, each identified by a stable room id.

### Display and Analysis

* The system shall display the current occupancy of each room.
* The system shall display the occupancy relative to the room capacity, so a room can be read at a glance as free, filling, or full.
* The system shall update the displayed occupancy without the user reloading the page.
* Users shall be able to view the occupancy history of a room over a selectable time window.
* Users shall be able to view the average weekly occupancy pattern of a room.
* The system shall forecast the occupancy of a room from its historical data.
* Users shall be able to search rooms by name and filter them by building, floor, and occupancy level.
* Users shall be able to pin individual rooms to the top of their dashboard.

### Room and Sensor Administration

* Administrators shall be able to create, edit, and delete rooms with name, building, floor, and capacity.
* The system shall list every sensor that has reported, with its claimed room, its effective room, and when it was last seen.
* The system shall make a sensor whose claimed room does not exist visible to an administrator instead of discarding its data silently.
* Administrators shall be able to assign a sensor to a room and to clear that assignment.
* The system shall prevent the deletion of a room that still has sensors assigned to it.
* Administrators shall be able to view the health data reported by each Raspberry Pi.

### User Accounts and Access

* Users shall log in with their existing HdM credentials.
* The system shall not store passwords.
* Occupancy data shall be visible to authenticated users only.
* Administrative actions shall require the administrator role.

## Technical Requirements

* The application shall be realized as a web application with separate frontend and backend.
* The architecture shall be modular so that further rooms and sensors can join later.
* Each room shall be equipped with a Raspberry Pi as its edge device and a TI IWR6843AOPEVM mmWave radar sensor.
* The Raspberry Pi shall process the sensor data locally in Python and transmit only a numeric result.
* Only anonymized numeric occupancy data (count, timestamp, room id, sensor id) shall cross the network; raw radar data shall stay on the edge device.
* The system shall comply with GDPR: it shall store neither raw sensor data nor personally identifiable information.
* The backend shall be developed with Spring Boot (Java 21) and shall expose a REST API.
* The frontend shall be implemented with React.
* Sensor data shall be transmitted over STOMP on a WebSocket.
* Time-series data shall be stored in InfluxDB; room metadata and the sensor registry in PostgreSQL (relational).
* Authentication shall run through Keycloak with federation of the existing HdM LDAP.
* Production traffic shall be encrypted (HTTPS, and WSS for the WebSocket).
* Every environment-dependent value shall be configurable without a code change.
* Deployment shall be done in Docker containers.
* Code versioning shall be done via GitHub.

## Non-Functional Requirements

* The architecture should be maintainable and extensible in the long term. (Maintainability)
* A new measurement should reach the dashboard within a few seconds, and ingestion should keep up with the sensor's frame rate without blocking read requests. (Performance)
* The dashboard should be readable at a glance and require no training. (Usability)
* Anonymization should happen on the sensor, before any data is transmitted. (Privacy by design)
* A fresh clone should reach a running system with live data in three commands, without hardware. (Reproducibility)
* A wrongly configured sensor should be visible and correctable rather than fail silently. (Operability)

## Traceability

Each area links to the milestone that delivered it and to the issues that carried the work. Every commit names its issue (`type: description #issue`, enforced by the commit check in CI), so a requirement can be followed from this table through the issue to the commits and the pull request that closed it.

| Requirement area | Milestone | Issues | Status |
| :--- | :--- | :--- | :--- |
| Sensor parsing and edge processing | [Raspberry Pi: Sensor Validation](https://github.com/Elhan-Salaji/OccuPi/milestone/11) | [#104](https://github.com/Elhan-Salaji/OccuPi/issues/104), [#107](https://github.com/Elhan-Salaji/OccuPi/issues/107), [#110](https://github.com/Elhan-Salaji/OccuPi/issues/110), [#164](https://github.com/Elhan-Salaji/OccuPi/issues/164), [#166](https://github.com/Elhan-Salaji/OccuPi/issues/166) | Done; physical calibration of a real room remains ([#108](https://github.com/Elhan-Salaji/OccuPi/issues/108)) |
| Occupancy ingestion and time-series storage | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#22](https://github.com/Elhan-Salaji/OccuPi/issues/22), [#30](https://github.com/Elhan-Salaji/OccuPi/issues/30), [#31](https://github.com/Elhan-Salaji/OccuPi/issues/31), [#106](https://github.com/Elhan-Salaji/OccuPi/issues/106), [#122](https://github.com/Elhan-Salaji/OccuPi/issues/122), [#177](https://github.com/Elhan-Salaji/OccuPi/issues/177) | Done |
| Room-to-sensor assignment and correction | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#310](https://github.com/Elhan-Salaji/OccuPi/issues/310), [#311](https://github.com/Elhan-Salaji/OccuPi/issues/311) | Done |
| Occupancy, chart, and forecast REST APIs | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#21](https://github.com/Elhan-Salaji/OccuPi/issues/21), [#23](https://github.com/Elhan-Salaji/OccuPi/issues/23), [#32](https://github.com/Elhan-Salaji/OccuPi/issues/32), [#199](https://github.com/Elhan-Salaji/OccuPi/issues/199), [#264](https://github.com/Elhan-Salaji/OccuPi/issues/264), [#278](https://github.com/Elhan-Salaji/OccuPi/issues/278) | Done |
| Room metadata CRUD | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#58](https://github.com/Elhan-Salaji/OccuPi/issues/58), [#219](https://github.com/Elhan-Salaji/OccuPi/issues/219), [#248](https://github.com/Elhan-Salaji/OccuPi/issues/248) | Done |
| Pi health metrics | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#114](https://github.com/Elhan-Salaji/OccuPi/issues/114), [#223](https://github.com/Elhan-Salaji/OccuPi/issues/223) | Done |
| Authentication (Keycloak + LDAP) | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#20](https://github.com/Elhan-Salaji/OccuPi/issues/20), [#34](https://github.com/Elhan-Salaji/OccuPi/issues/34), [#35](https://github.com/Elhan-Salaji/OccuPi/issues/35), [#113](https://github.com/Elhan-Salaji/OccuPi/issues/113), [#124](https://github.com/Elhan-Salaji/OccuPi/issues/124) | Done |
| Dashboard, analytics, admin panel | [Frontend: Core Pages](https://github.com/Elhan-Salaji/OccuPi/milestone/6) | 25 closed; open: [#190](https://github.com/Elhan-Salaji/OccuPi/issues/190), [#225](https://github.com/Elhan-Salaji/OccuPi/issues/225) | Done; two refinements open |
| Filters, search, pinning | [Frontend: Core Pages](https://github.com/Elhan-Salaji/OccuPi/milestone/6) | [#292](https://github.com/Elhan-Salaji/OccuPi/issues/292) | Done; pinning is per browser, backend persistence is open |
| Analytics and Grafana | [Frontend: Analytics & Advanced](https://github.com/Elhan-Salaji/OccuPi/milestone/7) | 20 closed, 12 open | In progress |
| Production deployment, TLS, auto-deploy | [System Integration & Go-Live](https://github.com/Elhan-Salaji/OccuPi/milestone/1) | [#96](https://github.com/Elhan-Salaji/OccuPi/issues/96), [#130](https://github.com/Elhan-Salaji/OccuPi/issues/130), [#136](https://github.com/Elhan-Salaji/OccuPi/issues/136), [#146](https://github.com/Elhan-Salaji/OccuPi/issues/146) | Live, milestone closed |
| One-command local stack | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#313](https://github.com/Elhan-Salaji/OccuPi/issues/313), [#314](https://github.com/Elhan-Salaji/OccuPi/issues/314), [#318](https://github.com/Elhan-Salaji/OccuPi/issues/318) | Done |
| Test coverage of the read path | [Backend: Core Implementation](https://github.com/Elhan-Salaji/OccuPi/milestone/2) | [#3](https://github.com/Elhan-Salaji/OccuPi/issues/3), [#126](https://github.com/Elhan-Salaji/OccuPi/issues/126) | Done |
| Security hardening | [Security Hardening](https://github.com/Elhan-Salaji/OccuPi/milestone/13) | 2 closed, 17 open | Deliberately deferred, see below |
| Documentation | [Dokumentation](https://github.com/Elhan-Salaji/OccuPi/milestone/9) | 12 closed, 3 open | In progress |

Security hardening is the one area that was scoped and then not built out. The threat model and the individual measures were written up as issues; the work behind them was ranked below finishing the functional system and did not happen. What that leaves exposed is listed under [Roadmap & Known Issues](Roadmap-and-Known-Issues), the most significant being the unauthenticated ingestion endpoint.

The [Roadmap & Known Issues](Roadmap-and-Known-Issues) page tracks what remains.

## Realization Notes

Three requirements changed shape during the build.

**People detection.** The original specification named DBSCAN clustering with scikit-learn on the Pi. The TI sensor runs people-tracking firmware that already produces a target list, so the Pi reads the detected-track count from that list instead of clustering a raw point cloud. The result is the same anonymized count with less compute on the edge, and the Pi's runtime dependencies stayed at `pyserial`, `stomp.py`, and `psutil`.

**Room assignment.** The first design had the Pi report its room id and the backend trust it. A typo then wrote points under a tag that matched no room, and the dashboard stayed silently empty. The room id became a claim that the sensor registry resolves, with an administrator override as the correction path ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)). The normal case stayed click-free.

**Room scope.** The system started aimed at a single room. Every layer keys on a `roomId`, so multi-room support fell out without extra work.

One requirement was dropped. The specification allowed a second sensor per room for accuracy. Moving the sensor to an overhead mount made one radar sufficient for the rooms in scope, and the model now ties one Pi to one radar to one room. A larger room needs a second Pi rather than a second radar on the same one.
