# Getting Started

This page gets you oriented in a few minutes and points you to the right page for whatever you came to do.

## What OccuPi is

OccuPi counts how many people are in a room without recording who they are. A millimetre-wave radar sensor sees movement, a Raspberry Pi turns each radar frame into a headcount, and a web dashboard shows the live and historical occupancy of rooms at HdM Stuttgart. No camera, no microphone, no personal data leaves the sensor. The [Architecture](Architecture) page has the full picture.

## Run it locally in three commands

Docker with Compose v2 is the only prerequisite:

```bash
git clone https://github.com/Elhan-Salaji/OccuPi.git
cd OccuPi/docker/local
docker compose up -d --build
```

The first start builds the backend and frontend and pulls the rest, which takes a few minutes. After that the dashboard at **http://localhost:3000** shows live occupancy per room without a single click. You need no sensor and no hardware: a simulated Pi fleet in `docker/local/mock/` sends immediately, and the backend seeds the matching rooms into PostgreSQL at startup.

The one value worth touching is `MOCK_ROOMS` in the committed `docker/local/.env`:

```
MOCK_ROOMS=006:20,011:15,137:30
```

Each `roomId:capacity` pair produces one virtual Pi (`mock-pi-<roomId>`) with its own occupancy curve, and the same list drives the room seed. The [Local Development](Local-Development) page covers ports, the auth flip, running services from source, and the sensor registry walkthrough.

## Where to go next

| You want to... | Read |
| :--- | :--- |
| Understand the design | [Architecture](Architecture), [Data Model](Data-Model) |
| Call the API | [API Reference](API-Reference) |
| Set up the sensor and Pi | [Hardware & Sensor Setup](Hardware-Setup) |
| Contribute code | [Contributing](Contributing), [Coding Guidelines](Coding-Guidelines), [Testing](Testing) |
| Deploy or operate the server | [Deployment](Deployment), [CI/CD](CI-CD) |
| Fix something that broke | The README's troubleshooting section, then [Local Development](Local-Development) or [Deployment](Deployment) |
| Know what data we keep | [Privacy & GDPR](Privacy-and-GDPR) |

## A note on login

The local stack runs the backend in the open `dev` profile, so the API answers without a token and the dashboard needs no login. To exercise the real flow, uncomment `SPRING_PROFILES_ACTIVE=prod` in `docker/local/.env` and rebuild the backend. The local Keycloak realm seeds two test accounts, `occupi-admin` / `occupi-admin` and `occupi-user` / `occupi-user`, and it also federates the HdM LDAP, so an HdM account works from the HdM network or over VPN.

On the server, accounts come from HdM LDAP only. Admin actions need the `admin` realm role, which an administrator assigns in the Keycloak console.
