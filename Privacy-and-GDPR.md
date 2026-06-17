# Privacy & GDPR

Privacy is the point of OccuPi, not an afterthought. The system is built so that personal data never exists to leak. This page states what the system collects, what it refuses to collect, and how that meets GDPR.

## Privacy by design

The radar produces a point cloud on the sensor. Counting happens there, on the device. Only a number leaves the edge. Nothing upstream ever sees a person, an image, or a raw signal, because the design removes that data before it travels.

## What the system collects

A stored measurement holds four things:

| Field | Example | Personal? |
| :--- | :--- | :--- |
| `roomId` | `room-101` | No, it names a room |
| `sensorId` | `sensor-01` | No, it names a device |
| `count` | `12` | No, a headcount is not a person |
| `timestamp` | `2026-06-17T10:00:00Z` | No |

A count of twelve people in a room at ten o'clock identifies nobody. There is no way to walk that number back to an individual, because the data that could do so never left the sensor.

## What the system does not collect

- No camera images and no video.
- No audio.
- No raw radar point cloud crosses the network or reaches storage.
- No names, no device identifiers tied to a person, no location of an individual.
- No tracking of who entered or left, only how many are present.

## How this meets GDPR

- **No personal data stored.** The measurements hold no personally identifiable information, so the heavy obligations around personal data do not attach to the occupancy store.
- **Data minimisation.** The system keeps a count and nothing more, which is the least it needs to do its job.
- **Privacy by design and by default.** Anonymisation happens at the edge, before transmission, as the default and only path.
- **Encrypted transport.** Production traffic runs over HTTPS, and the sensor stream runs over a secured WebSocket.
- **Access control.** The dashboard sits behind Keycloak, which federates the HdM LDAP. Room management needs the `admin` role.
- **Network isolation.** InfluxDB and PostgreSQL have no public port; only the host Nginx is exposed. See [Deployment](Deployment).

## Where data lives

| Store | Contents | Personal data |
| :--- | :--- | :--- |
| InfluxDB | Occupancy counts and Pi metrics | None |
| PostgreSQL (`occupi`) | Room metadata (name, building, floor, capacity) | None |
| PostgreSQL (`keycloak`) | Keycloak's own user and session data | Managed by Keycloak; OccuPi stores no passwords |

The [Data Model](Data-Model) page describes the exact schemas.

## Authentication data

OccuPi stores no credentials. Keycloak handles login and federates the existing HdM LDAP, so the project never holds a password. Tokens are validated statelessly against Keycloak's public keys; see [Architecture](Architecture).

## Open items

These hardening steps are tracked on [Roadmap & Known Issues](Roadmap-and-Known-Issues):

- A retention policy for the occupancy time series (how long counts are kept).
- Token authentication on InfluxDB (today it is network-isolated but unauthenticated).
- A token on the `/ws` ingestion endpoint so only the Pi can write.
