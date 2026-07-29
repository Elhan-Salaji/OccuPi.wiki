OccuPi counts how many people are in a room without recording who they are. A millimetre-wave radar sensor sees movement and position, a Raspberry Pi turns each radar frame into a single number (the headcount), and a web dashboard shows the live and historical occupancy of rooms at HdM Stuttgart. No camera, no microphone, no personal data leaves the sensor.

**Production:** https://occupi.mi.hdm-stuttgart.de (reachable from the HdM network or VPN). **New here?** Start with [Getting Started](Getting-Started).

## How it works

```mermaid
flowchart LR
    SENSOR["mmWave radar\nTI IWR6843AOP"] -->|"serial UART"| PI["Raspberry Pi\nparse frame + count"]
    PI -->|"STOMP / WebSocket"| BE["Spring Boot\nbackend"]
    BE -->|"occupancy time series"| INFLUX[("InfluxDB 3")]
    BE -->|"room metadata"| PG[("PostgreSQL 16")]
    BE -->|"REST + JWT"| FE["React dashboard"]
    KC["Keycloak\n(HdM LDAP)"] -.->|"OAuth2 / OIDC login"| FE
    KC -.->|"JWKS"| BE
    INFLUX -.->|"analytics queries"| GRAFANA["Grafana"]
```

The radar reports detected targets per frame. The Raspberry Pi reads that count, attaches its room id and a timestamp, and streams it to the backend over a WebSocket. The room id is a *claim*: the backend's sensor registry resolves it against the known rooms, so a typo on the Pi shows up in the admin panel instead of writing data under a tag nobody ever queries ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)). The backend writes each measurement to InfluxDB and serves it to the dashboard through a REST API. Room metadata (name, building, floor, capacity) lives in PostgreSQL. Keycloak handles login against the HdM LDAP. Grafana reads InfluxDB directly for the deeper analytics views.

The [Architecture](Architecture) page expands this into context, container, and sequence diagrams.

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Sensor | Texas Instruments IWR6843AOPEVM (60 GHz mmWave), Overhead 3D People Tracking firmware |
| Edge | Raspberry Pi, Python 3.12, `pyserial`, `stomp.py`, `psutil` |
| Backend | Java 21, Spring Boot 4.0.5, Maven |
| Messaging | STOMP over WebSocket |
| Time-series store | InfluxDB 3.9 Core |
| Metadata store | PostgreSQL 16 |
| Auth | Keycloak 26.2, OAuth2 / OIDC, HdM LDAP federation |
| Frontend | React 19, Vite 8, TypeScript, Tailwind CSS 4, Zustand, Recharts |
| Analytics | Grafana 11.6 (FlightSQL against InfluxDB) |
| Runtime | Docker Compose, GitHub Actions |

## Repository layout

| Path | Contents |
| :--- | :--- |
| `backend/` | Spring Boot service (package-by-feature under `com.occupi.feature.*`) |
| `frontend/` | React single-page app |
| `raspberry/` | The real Pi sender; `raspberry/docker/` runs it as one container |
| `docker/local/` | The full local stack out of the box, including a simulated Pi fleet |
| `docker/server/` | The deployed stack, every value required in its own `.env` |
| `docker/shared/` | Files both stacks mount: Postgres init, Grafana dashboard |
| `deploy/` | Host Nginx config, the systemd auto-deploy timer, the demo seed |
| `.github/` | CI workflows, issue template, commit-message check |

Which directory you start decides the environment. There are no overlays to combine and no `.env` to assemble by hand ([ADR 0003](Architecture-Decision-Records#adr-0003-repo-layout-local-and-server)).

## Team

| Name | Mail | Links |
| :--- | :--- | :--- |
| **Elhan Salaji** | [![HdM Mail](https://img.shields.io/badge/HdM-es171@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:es171@hdm-stuttgart.de)<br>[![Gmail](https://img.shields.io/badge/Gmail-elhan.salaji2001@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:elhan.salaji2001@gmail.com) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/elhan-salaji-92525b283) |
| **Jan Kammerer** | [![HdM Mail](https://img.shields.io/badge/HdM-jk305@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:jk305@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jan-christian-kammerer-a51280363/) |
| **Robin Philippi** | [![HdM Mail](https://img.shields.io/badge/HdM-rp038@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rp038@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/robin-philippi-8569a8336?utm_source=share_via&utm_content=profile&utm_medium=member_ios)|
| **Thu Duong** | [![HdM Mail](https://img.shields.io/badge/HdM-td057@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:td057@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thuhienduong/) |
| **Rafail Borowski**| [![HdM Mail](https://img.shields.io/badge/HdM-rb103@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rb103@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafail-borowski-4a52b4347/) |

## Explore the wiki

- **Start here**: [Getting Started](Getting-Started) for a quick run-through, or [Project Documentation](Project-Documentation) for the whole project in one read: what it does, how to run it, the architectural decisions, the known issues, and what the team would do differently.
- **Architecture**: the [design](Architecture), the [decisions](Architecture-Decision-Records), the [data model](Data-Model), and the [concurrency model](Concurrency).
- **Reference**: the [API](API-Reference), the [hardware and sensor setup](Hardware-Setup), and the [glossary](Glossary).
- **Development**: [requirements](Requirements), [local setup](Local-Development), the [Git workflow](Git-Workflow), [coding guidelines](Coding-Guidelines), and [testing](Testing).
- **Operations**: [deployment](Deployment) and the [CI/CD pipeline](CI-CD).
- **Project & policies**: the [project documentation](Project-Documentation), the [reflections](Reflection), [privacy & GDPR](Privacy-and-GDPR), the [AI tooling account](AI-Tool-Usage), the [roadmap](Roadmap-and-Known-Issues), and [resources](Resources).
