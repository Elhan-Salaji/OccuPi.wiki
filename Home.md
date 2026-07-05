# OccuPi

[![Backend CI](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/backend-ci.yml)
[![Frontend CI](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/frontend-ci.yml/badge.svg)](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/frontend-ci.yml)
[![Build & Push Images](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/images.yml/badge.svg)](https://github.com/Elhan-Salaji/OccuPi/actions/workflows/images.yml)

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

The radar reports detected targets per frame. The Raspberry Pi reads that count, attaches a room id and timestamp, and streams it to the backend over a WebSocket. The backend writes each measurement to InfluxDB and serves it to the dashboard through a REST API. Room metadata (name, building, floor, capacity) lives in PostgreSQL. Keycloak handles login against the HdM LDAP. Grafana reads InfluxDB directly for the deeper analytics views.

The [Architecture](Architecture) page expands this into context, container, and sequence diagrams.

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Sensor | Texas Instruments IWR6843AOPEVM (60 GHz mmWave) |
| Edge | Raspberry Pi, Python 3.11+, `pyserial`, `stomp.py` |
| Backend | Java 21, Spring Boot 4.0.5, Maven |
| Messaging | STOMP over WebSocket |
| Time-series store | InfluxDB 3 Core |
| Metadata store | PostgreSQL 16 |
| Auth | Keycloak 26.2, OAuth2 / OIDC, HdM LDAP federation |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS, Zustand |
| Analytics | Grafana |
| Runtime | Docker Compose, GitHub Actions, GHCR |

## Repository layout

| Path | Contents |
| :--- | :--- |
| `backend/` | Spring Boot service (package-by-feature under `com.occupi.feature.*`) |
| `frontend/` | React single-page app |
| `raspberry/` | Edge code: sensor parsing, occupancy mapping, STOMP sender |
| `docker/` | Compose base + local/server overlays, Keycloak realm, Postgres init |
| `deploy/` | Host Nginx config and the systemd auto-deploy timer |
| `.github/` | CI workflows, issue template, commit-message check |

## Team

| Name | Mail | Links |
| :--- | :--- | :--- |
| **Elhan Salaji** | [![HdM Mail](https://img.shields.io/badge/HdM-es171@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:es171@hdm-stuttgart.de)<br>[![Gmail](https://img.shields.io/badge/Gmail-elhan.salaji2001@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:elhan.salaji2001@gmail.com) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/elhan-salaji-92525b283) |
| **Jan Kammerer** | [![HdM Mail](https://img.shields.io/badge/HdM-jk305@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:jk305@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jan-christian-kammerer-a51280363/) |
| **Robin Philippi** | [![HdM Mail](https://img.shields.io/badge/HdM-rp038@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rp038@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/robin-philippi-8569a8336?utm_source=share_via&utm_content=profile&utm_medium=member_ios)|
| **Thu Duong** | [![HdM Mail](https://img.shields.io/badge/HdM-td057@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:td057@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thuhienduong/) |
| **Rafail Borowski**| [![HdM Mail](https://img.shields.io/badge/HdM-rb103@hdm--stuttgart.de-005B9F?style=flat-square)](mailto:rb103@hdm-stuttgart.de) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafail-borowski-4a52b4347/) |

## Explore the wiki

- **Start here**: [Getting Started](Getting-Started) for a quick run-through.
- **Architecture**: the [design](Architecture), the [decisions](Architecture-Decision-Records), the [data model](Data-Model), and the [concurrency model](Concurrency).
- **Reference**: the [API](API-Reference), the [hardware and sensor setup](Hardware-Setup), and the [glossary](Glossary).
- **Development**: [requirements](Requirements), [local setup](Local-Development), the [Git workflow](Git-Workflow), [coding guidelines](Coding-Guidelines), [testing](Testing), and [contributing](Contributing).
- **Operations**: [deployment](Deployment), the [CI/CD pipeline](CI-CD), and [FAQ & troubleshooting](FAQ-and-Troubleshooting).
- **Project & policies**: [privacy & GDPR](Privacy-and-GDPR), the [AI tooling account](AI-Tool-Usage), the [roadmap](Roadmap-and-Known-Issues), and [resources](Resources).
