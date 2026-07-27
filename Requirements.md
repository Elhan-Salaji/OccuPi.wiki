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

| Requirement area | Milestone | Status |
| :--- | :--- | :--- |
| Sensor parsing and edge processing | Raspberry Pi: Sensor Validation | Done; physical calibration of a real room remains (#108) |
| Occupancy ingestion and time-series storage | Backend: Core Implementation | Done |
| Room-to-sensor assignment and correction | Backend: Core Implementation | Done (#310, #311) |
| Occupancy, chart, and forecast REST APIs | Backend: Core Implementation | Done |
| Room metadata CRUD | Backend: Core Implementation | Done |
| Authentication (Keycloak + LDAP) | Backend: Core Implementation | Done |
| Dashboard, analytics, admin panel | Frontend: Core Pages | Done; two refinements open |
| Filters, search, pinning | Frontend: Core Pages | Done; pinning is per browser, backend persistence is #292 |
| Analytics and Grafana | Frontend: Analytics & Advanced | In progress, 12 open |
| Production deployment, TLS, auto-deploy | System Integration & Go-Live | Live, milestone closed |
| One-command local stack | Backend: Core Implementation | Done (#313, #314, #318) |
| Security hardening | Security Hardening | In progress, 17 open |
| Documentation | Dokumentation | In progress, 3 open |

The [Roadmap & Known Issues](Roadmap-and-Known-Issues) page tracks what remains.

## Realization Notes

Three requirements changed shape during the build.

**People detection.** The original specification named DBSCAN clustering with scikit-learn on the Pi. The TI sensor runs people-tracking firmware that already produces a target list, so the Pi reads the detected-track count from that list instead of clustering a raw point cloud. The result is the same anonymized count with less compute on the edge, and the Pi's runtime dependencies stayed at `pyserial`, `stomp.py`, and `psutil`.

**Room assignment.** The first design had the Pi report its room id and the backend trust it. A typo then wrote points under a tag that matched no room, and the dashboard stayed silently empty. The room id became a claim that the sensor registry resolves, with an administrator override as the correction path ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)). The normal case stayed click-free.

**Room scope.** The system started aimed at a single room. Every layer keys on a `roomId`, so multi-room support fell out without extra work.

One requirement was dropped. The specification allowed a second sensor per room for accuracy. Moving the sensor to an overhead mount made one radar sufficient for the rooms in scope, and the model now ties one Pi to one radar to one room. A larger room needs a second Pi rather than a second radar on the same one.
