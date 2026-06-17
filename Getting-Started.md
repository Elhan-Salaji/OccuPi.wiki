# Getting Started

New to OccuPi? Start here. This page gets you oriented in a few minutes and points you to the right page for whatever you came to do.

## What OccuPi is

OccuPi counts how many people are in a room without recording who they are. A millimetre-wave radar sensor sees movement, a Raspberry Pi turns each radar frame into a headcount, and a web dashboard shows the live and historical occupancy of rooms at HdM Stuttgart. No camera, no microphone, no personal data leaves the sensor. The [Architecture](Architecture) page has the full picture.

## Run it locally in two steps

You need Docker. From the repository root:

```bash
cd docker
docker compose up -d --build
```

That brings up the backend, frontend, Keycloak, InfluxDB, and PostgreSQL. Open the app at **http://localhost:3000**. The backend runs in the open dev profile, so you need no login token to call the API.

No sensor on your desk? The Raspberry Pi sender has a mock mode (`USE_MOCK = True` in `raspberry/main.py`) that streams generated occupancy data through the real path, so the dashboard fills with realistic numbers.

The [Local Development](Local-Development) page covers profiles, hot reload, ports, and the test pages in depth.

## Where to go next

| You want to... | Read |
| :--- | :--- |
| Understand the design | [Architecture](Architecture), [Data Model](Data-Model) |
| Call the API | [API Reference](API-Reference) |
| Set up the sensor and Pi | [Hardware & Sensor Setup](Hardware-Setup) |
| Contribute code | [Contributing](Contributing), [Coding Guidelines](Coding-Guidelines), [Testing](Testing) |
| Deploy or operate the server | [Deployment](Deployment), [CI/CD](CI-CD) |
| Fix something that broke | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |
| Know what data we keep | [Privacy & GDPR](Privacy-and-GDPR) |

## A note on login

Against the real HdM realm, Keycloak federates the HdM LDAP, so login needs the HdM network or VPN. For offline UI work there is a development bypass in the frontend; see [Local Development](Local-Development#local-login-bypass).
