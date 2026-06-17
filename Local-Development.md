# Local Development

How to run the whole stack on your machine. Docker brings up the services; the frontend can run containerized or with hot reload.

## Prerequisites

- Docker and Docker Compose
- Java 21 and the Maven wrapper (`./mvnw`, included) for backend work
- Node 22+ and npm for frontend work

## Bring up the stack

```bash
cd docker
docker compose up -d --build
```

`docker compose` auto-merges `docker-compose.yml` (base) with `docker-compose.override.yml` (local). The override builds the backend and frontend from source, publishes all ports, and runs the backend in the open **dev** profile. Use `--build` after source changes; without it Compose reuses the last image, which may be a previously pulled GHCR build.

To stop:

```bash
docker compose down        # add -v to also drop the data volumes
```

## Ports

| Service | URL | Notes |
| :--- | :--- | :--- |
| Frontend (built SPA) | http://localhost:3000 | Served by Nginx in the container |
| Frontend (hot reload) | http://localhost:5173 | Vite dev server, run separately |
| Backend API | http://localhost:8080 | dev profile, no auth |
| Swagger UI | http://localhost:8080/swagger-ui.html | OpenAPI explorer |
| Keycloak | http://localhost:8180 | admin console, `start-dev` |
| InfluxDB | http://localhost:8181 | `--without-auth` |
| PostgreSQL | localhost:5432 | databases `occupi` and `keycloak` |

## Working on the backend

For active backend work, run the infra in Docker and the backend from source so you get fast restarts:

```bash
cd docker
docker compose up -d influxdb postgres keycloak
cd ../backend
./mvnw spring-boot:run
```

The dev profile leaves every endpoint open. To exercise the real auth rules locally, start the backend in the prod profile:

```bash
cd docker
SPRING_PROFILES_ACTIVE=prod docker compose up -d
```

Run the test suite before opening a pull request:

```bash
cd backend
./mvnw test
```

Testcontainers on a Colima host needs a few environment hints; see [Testing](Testing).

## Working on the frontend

For hot reload, run Vite directly against the Dockerized backend and Keycloak:

```bash
npm --prefix frontend install     # first time
npm --prefix frontend run dev     # http://localhost:5173
```

The frontend reads its Keycloak and API URLs from `VITE_*` variables, with localhost defaults baked in, so it works against the local stack out of the box.

### Local login bypass

`frontend/src/hooks/useAuthStore.ts` has a development bypass that logs you in as a `dev` admin without Keycloak, so the UI works offline. Remove those three lines in `initializeAuth` to restore the real Keycloak password-grant login. The real login needs Keycloak running and, against the HdM realm, the HdM network or VPN.

## Configuration

Secrets and host config live in `docker/.env`, which is git-ignored. Copy the example to start:

```bash
cd docker
cp .env.example .env
```

For local use the defaults are fine (`POSTGRES_USER`/`POSTGRES_PASSWORD` = `occupi`, Keycloak admin `admin`/`admin`). The [Deployment](Deployment) page covers the values that must change for the server.

## Simulating the sensor

You do not need the radar to develop. The Raspberry Pi sender ships a mock mode (`USE_MOCK = True` in `raspberry/main.py`) that feeds generated frames through the same queue and STOMP path, so the backend receives realistic occupancy data.
