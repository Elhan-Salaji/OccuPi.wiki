# FAQ & Troubleshooting

Answers to the questions that come up most, grouped by where they bite. If something here points at a deeper page, follow the link.

## Login and access

**Login fails with "Keine Verbindung zu Keycloak".** The browser cannot reach Keycloak. Check that the stack is running, and against the HdM realm that you are on the HdM network or VPN. Locally, the seeded test accounts `occupi-admin` / `occupi-admin` and `occupi-user` / `occupi-user` work without any HdM connection.

**The local Keycloak admin console says "HTTPS required".** The `master` realm is created by Keycloak itself and never imported, so the realm file cannot relax it. The `keycloak-init` one-shot service in the local stack does that on every start. If the console is still locked, check that the service ran: `docker compose logs keycloak-init`.

**Login page loads but rejects my credentials.** Against the HdM realm you need a valid HdM account, since Keycloak federates the HdM LDAP read-only. An `invalid_grant` response means the username or password is wrong. Note that HdM login uses the username, not the email address.

**I can log in but admin actions return `403`.** Admin actions need the `admin` realm role. Locally, use `occupi-admin`. On the server, an administrator assigns the role in the Keycloak console under Realm occupi, Users, Role mapping.

**`GET /api/...` returns `401`.** That is correct in the prod profile without a token. In local development the backend runs the open dev profile, so the API answers without auth. See [API Reference](API-Reference#base-url-and-authentication).

**The browser WebSocket will not connect.** Browsers use the SockJS endpoint `/ws/occupancy`; the raw `/ws` endpoint is for the Pi and native clients. Allowed origins come from `CORS_ALLOWED_ORIGINS`, which defaults to any localhost port plus the production host.

## Data and the dashboard

**The dashboard shows a "mock data" banner or example rooms.** The frontend fell back because `/api/rooms` plus `/api/occupancy/all` returned nothing or errored. In the local stack that points at the backend or the mock container: check `docker compose ps` and `docker compose logs backend mock`.

**A room stays empty although its Pi is sending.** Open the admin panel's sensor section, or call `GET /api/sensors`. A device with status `UNRESOLVED` claims a room id that does not exist, and its points are dropped and counted rather than stored. Fix the Pi's `ROOM_ID`, or assign a room right there. The assignment holds until the Pi reports a new claim from an edited `.env`.

**I corrected a sensor's room, but the old data is still under the wrong room.** That is by design. A correction applies from that moment on, because InfluxDB 3 cannot rewrite tags on existing points ([ADR 0002](Architecture-Decision-Records#adr-0002-sensor-claim-and-admin-override)).

**A sender inside a container cannot reach a backend on the same host.** Inside a container, `localhost` is the container itself. Use `host.docker.internal` when running the mock fleet against a source-run backend, or the real address from a Pi.

**The forecast is empty or low-confidence.** The forecast uses weighted historical averages, so it needs several weeks of data before `confidence` rises. An empty result on fresh data is expected, not a bug.

**A chart has holes in it.** A slot with no readings is returned with `count: null` on purpose, so a gap in the data is distinguishable from a measured zero and the time axis stays continuous.

## Local development

**A port is already in use.** The local stack publishes frontend `:3000`, Grafana `:3001`, PostgreSQL `:5432`, backend `:8080`, Keycloak `:8180`, and InfluxDB `:8181`. Stop whatever else holds the port, or change the mapping. The full table is on [Local Development](Local-Development#ports).

**I changed the Keycloak realm file and nothing happened.** `--import-realm` only imports into an empty Keycloak database. Run `docker compose down -v && docker compose up -d --build`.

**I changed `MOCK_ROOMS` and the old rooms are still there.** The seeder only creates what is missing and never deletes. Remove the rooms in the admin panel, or reset the stack with `docker compose down -v`.

**The Testcontainers integration tests fail or are skipped.** They need a running Docker host and skip when none is present. On a Colima host, set the Docker socket and API-version hints from [Testing](Testing#running-the-tests).

## Deployment

**`docker compose config` fails in `docker/server/`.** Intended. Every required variable uses `${VAR:?}`, and the message names the one that is missing from your `.env`.

**The InfluxDB healthcheck stays red on a fresh server.** Expected on the very first start, before an admin token exists. Create it with `docker exec occupi-influxdb3 influxdb3 create token --admin`, put it into `.env` as `INFLUXDB_TOKEN`, and bring the stack up again. The healthcheck sends the token, so it cannot pass without one.

**Data looks gone after moving to `docker/server/`.** Compose derives its project name from the directory, which would create fresh volumes. The server stack pins `name: occupi` and attaches the existing volumes (`docker_influxdb3-data`, `docker_postgres-data`) as external. On a fresh host, create them once with `docker volume create`.

**The server froze during a deploy.** An on-server build exhausted the swapless VM's RAM (#140). The server builds from source again, so the swap file is a prerequisite and the deploy script builds one service at a time. Never run two builds in parallel by hand.

**InfluxDB pins the CPU and the server becomes unresponsive.** Keep occupancy queries time-bounded. The server compose carries a container resource cap, but auto-deploy never recreates infrastructure, so apply it once by hand with `docker compose up -d influxdb` in `docker/server/`. Background: #273.

**A deploy failed and the site is still up.** That is the health gate doing its job: the script rolled back to the last good commit and recorded the bad one, so the next tick does not retry it. Check `journalctl -u occupi-autodeploy -n 100 --no-pager`.

**Swagger UI returns 404 in production.** The backend serves it directly, and the production Nginx proxies only `/api`, `/ws`, and `/auth`.

## CI/CD and operations

**How long until my merge is live?** Roughly five to ten minutes. The timer picks up the new commit on `develop`, builds backend and frontend from source, and health-gates the restart.

**Deploy now, or pause automatic deploys.**

```bash
systemctl start occupi-autodeploy.service     # deploy now
systemctl stop occupi-autodeploy.timer        # pause
systemctl start occupi-autodeploy.timer       # resume
```

**Where are the logs?**

```bash
journalctl -u occupi-autodeploy -n 100 --no-pager   # deploy logs
cd /home/Elhan/Occupi/docker/server && docker compose logs <service>
```

**How do I reach Grafana on the server?** It listens on `127.0.0.1:3001` and is not routed through Nginx. Tunnel in with `ssh -L 3001:127.0.0.1:3001 <server>`, then open http://localhost:3001.

**The demo dashboard looks stale.** Re-run `python3 /home/Elhan/Occupi/deploy/seed-demo-data.py` on the server. The shaped last values age out of the seven-day lookback window, and each run drops and reseeds the whole table, so repeating it is safe.
