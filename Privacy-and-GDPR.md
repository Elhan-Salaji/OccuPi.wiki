# Privacy & GDPR

Privacy is the point of OccuPi, not an afterthought. The system is built so that personal data never exists to leak. This page states what the system collects, what it refuses to collect, and how that meets GDPR.

## Privacy by design

The radar produces a point cloud on the sensor. Counting happens there, on the device. Only a number leaves the edge. Nothing upstream ever sees a person, an image, or a raw signal, because the design removes that data before it travels.

## What the system collects

A stored measurement holds four things:

| Field | Example | Personal? |
| :--- | :--- | :--- |
| `roomId` | `137` | No, it names a room |
| `sensorId` | `pi-bibliothek` | No, it names a device |
| `count` | `12` | No, a headcount is not a person |
| `timestamp` | `2026-06-17T10:00:00Z` | No |

A count of twelve people in a room at ten o'clock identifies nobody. There is no way to walk that number back to an individual, because the data that could do so never left the sensor.

Alongside those, the system stores Pi health metrics (CPU, memory, queue depth, throughput) per `sensorId`, and a registry row per device with its claimed room, its admin assignment, and when it was last seen. All of it describes hardware, not people.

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
- **Encrypted transport.** Production traffic runs over HTTPS, and the sensor stream runs over WSS through the same Nginx endpoint.
- **Access control.** The dashboard sits behind Keycloak, which federates the HdM LDAP. Room and sensor management needs the `admin` role, enforced at the URL level and again on the controller method.
- **Network isolation.** InfluxDB, PostgreSQL, and Grafana bind to `127.0.0.1` on the server; only the host Nginx is exposed. See [Deployment](Deployment).

## Where data lives

| Store | Contents | Personal data |
| :--- | :--- | :--- |
| InfluxDB | Occupancy counts and Pi health metrics | None |
| PostgreSQL (`occupi`) | Room metadata and the sensor registry | None |
| PostgreSQL (`keycloak`) | Keycloak's own user and session data | Managed by Keycloak; OccuPi stores no passwords |

The [Data Model](Data-Model) page describes the exact schemas.

## Authentication data

OccuPi stores no credentials. Keycloak handles login and federates the existing HdM LDAP read-only, so the project never holds a password. Tokens are validated statelessly against Keycloak's public keys; see [Architecture](Architecture).

The frontend currently obtains its token through the OAuth2 password grant, which means the user's credentials pass through the app on their way to Keycloak. Moving to Authorization Code with PKCE, so the password only ever reaches Keycloak's own login page, is tracked in #254. The token is kept in `localStorage` today, which #256 addresses.

## Open items

These hardening steps are tracked in the Security Hardening milestone and summarized on [Roadmap & Known Issues](Roadmap-and-Known-Issues):

- A retention policy for the occupancy time series. Nothing expires today.
- Authentication on the `/ws` ingestion endpoint so only a known device can write (#251), plus validation and rate limiting on inbound messages (#252).
- InfluxDB authentication in every environment (#260). The server stack already runs with token auth; the local stack runs without it, with the port bound to your machine only.
- Authorization Code with PKCE instead of the password grant (#254), and getting the JWT out of `localStorage` (#256).
