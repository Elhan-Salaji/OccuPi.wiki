# Local Development

How to run the whole stack on your machine. `docker/local/` brings up everything including simulated sensors; individual services can run from source alongside it.

## Prerequisites

- Docker with Compose v2
- Java 21 and the Maven wrapper (`./mvnw`, included) for backend work
- Node 24 and npm for frontend work
- Python 3.12 for the Pi sender or the mock fleet

## Bring up the stack

```bash
cd docker/local
docker compose up -d --build
```

That starts the backend, frontend, PostgreSQL, Keycloak, InfluxDB, Grafana, and a mock Pi fleet. The first build takes a few minutes. After that the dashboard shows live occupancy per room without any further setup: the simulated Pis send immediately, and the backend seeds their rooms into PostgreSQL at startup.

To stop:

```bash
docker compose down        # add -v to also drop the data volumes
```

The volumes belong to this stack alone; the server stack has its own.

## Ports

| Service | URL | Access |
| :--- | :--- | :--- |
| Dashboard (frontend) | http://localhost:3000 | open (dev profile) |
| Backend API | http://localhost:8080/api | open (dev profile) |
| Swagger UI | http://localhost:8080/swagger-ui.html | open |
| Keycloak | http://localhost:8180 | admin / admin (console) |
| Grafana | http://localhost:3001 | admin / admin |
| InfluxDB 3 | http://localhost:8181 | no auth, bound to localhost only |
| PostgreSQL | localhost:5432 | occupi / occupi |

## Configuration

`docker/local/.env` is committed on purpose: it holds no secrets, only working local defaults, and the stack runs unchanged. The one value you are expected to touch:

```
MOCK_ROOMS=006:20,011:15,137:30
```

Each `roomId:capacity` pair produces one virtual Pi (`mock-pi-<roomId>`) that claims its room and follows its own occupancy curve, and the same list seeds exactly those rooms into PostgreSQL. Apply a change with `docker compose up -d`; the seeder only creates what is missing and never overwrites.

Everything else in the file is commented out with a working default: the simulated data rates (`MOCK_OCCUPANCY_INTERVAL`, `MOCK_METRICS_INTERVAL`), the infrastructure credentials, and the auth switch below.

## Testing the auth flow

The backend runs the open `dev` profile by default. For the full login flow:

1. Uncomment `SPRING_PROFILES_ACTIVE=prod` in `docker/local/.env`.
2. `docker compose up -d --build backend`. The frontend needs no rebuild, since it talks to Keycloak either way.
3. Log in as the seeded test admin `occupi-admin` / `occupi-admin`, or `occupi-user` / `occupi-user` without admin rights. Inside the HdM network or over VPN, a real HdM account works too through the LDAP federation.

The local realm runs with `sslRequired: none`, because the stack speaks plain HTTP on localhost throughout and TLS is Nginx's job on the server. With the server value (`external`), Keycloak answers "HTTPS required" as soon as a request does not come from an address it considers local. A one-shot `keycloak-init` service applies the same relaxation to the `master` realm on every start, which Keycloak creates itself and never imports; without it the admin console stays locked under Docker Desktop.

Realm changes only import into an empty Keycloak database. After editing `keycloak/realm-local.json`, run `docker compose down -v && docker compose up -d --build`.

## Trying the sensor registry

Every Pi that has ever reported appears in the admin panel's sensor section and under `GET /api/sensors`. Two things are worth trying:

```bash
# A device claiming a room that does not exist
docker compose run --rm -e MOCK_ROOMS=nope-999:10 mock
```

`mock-pi-nope-999` shows up as unresolved, and its data is dropped and counted instead of being stored invisibly. Assign it a real room in the panel, and the counts land there from that moment on.

Changing an assignment in the panel moves the data stream with the next message. When the Pi later reports a NEW claim, from an edited `.env`, the assignment expires by itself: the fresh `.env` wins.

## Working on the backend

Run the infrastructure in Docker and the backend from source for fast restarts:

```bash
cd docker/local
docker compose up -d influxdb postgres keycloak

cd ../../backend
./mvnw spring-boot:run
```

The backend defaults to the `dev` profile, so no auth. It expects InfluxDB on `:8181` and PostgreSQL on `:5432`, which the containers above provide. Start it with `SPRING_PROFILES_ACTIVE=prod` for the authenticated path.

To feed that source-run backend with data, point the mock fleet at your host:

```bash
cd docker/local
docker compose run --rm -e BACKEND_HOST=host.docker.internal mock
```

Inside a container, `localhost` is the container itself, which is why this needs `host.docker.internal`.

Run the test suite before opening a pull request:

```bash
cd backend
./mvnw test
```

Testcontainers on a Colima host needs a few environment hints; see [Testing](Testing).

## Working on the frontend

For hot reload, run Vite against the Dockerized backend and Keycloak:

```bash
cd frontend
cp .env.example .env      # localhost:8080/api and localhost:8180
npm ci
npm run dev               # http://localhost:5173
```

`npm run build` produces the static bundle, and the `VITE_*` values are inlined at build time. The local Keycloak realm allows `:5173` as an origin, so login works from the dev server too.

Before a pull request:

```bash
npm run lint
npm run build
```

## Working on the Pi sender

`raspberry/` holds only what runs on real hardware. To run its tests:

```bash
cd raspberry
pip install -r requirements-dev.txt
python -m pytest
```

The simulated fleet lives in `docker/local/mock/` and has its own tests under `docker/local/mock/tests/`. Both suites run in the Python CI workflow.

## Grafana

http://localhost:3001 with admin / admin. The InfluxDB FlightSQL datasource and the "OccuPi — Raumbelegung" dashboard are provisioned from `docker/shared/grafana/`, and the dashboard's `$room` variable lists every room that has reported data.
