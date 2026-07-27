# Deployment

OccuPi runs in production at `https://occupi.mi.hdm-stuttgart.de`. The server builds backend and frontend from source, and a systemd timer deploys every new commit on `develop`. This page covers the topology, the deploy commands, the one-time bootstrap steps, and how to operate the automation.

## Server topology

```mermaid
flowchart TB
    internet(["Internet / HdM VPN"]) -->|"https :443"| nginx["Host Nginx\n(systemd, TLS)"]
    nginx -->|"/"| fe["frontend\n127.0.0.1:3000"]
    nginx -->|"/api, /ws"| be["backend\n127.0.0.1:8080"]
    nginx -->|"/auth"| kc["keycloak\n127.0.0.1:8180"]
    be --> influx[("influxdb\n127.0.0.1:8181")]
    be --> pg[("postgres\n127.0.0.1:5432")]
    kc --> pg
    gf["grafana\n127.0.0.1:3001\n(SSH tunnel only)"] --> influx
```

- **Host:** `occupi.mi.hdm-stuttgart.de`, repo at `/home/Elhan/Occupi`, a Proxmox LXC container with one core.
- **Host Nginx** runs as a systemd service rather than in Compose, terminates TLS with a Let's Encrypt certificate, and routes by path: `/` to the frontend, `/api` and `/ws` to the backend, `/auth` to Keycloak. The config is versioned at `deploy/nginx/occupi.conf`.
- Every container port binds to `127.0.0.1`, so only the host Nginx reaches them. Grafana is deliberately not routed through Nginx.

## The server stack

Everything lives in `docker/server/`, with no overlays to combine ([ADR 0003](Architecture-Decision-Records#adr-0003-repo-layout-local-and-server)):

```bash
cd docker/server
cp .env.example .env     # fill in EVERY value; the comments explain each one
docker compose config    # validates the .env, aborts on anything missing
docker compose up -d --build
```

The compose file uses `${VAR:?}` for every required value, so a missing variable fails the run with a message naming it. There are no silent default passwords. Backend and frontend build from the repo checkout, and the frontend's `VITE_*` URLs are derived from `PUBLIC_HOST` ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)).

### Volumes carry the old project prefix

InfluxDB and PostgreSQL attach externally to `docker_influxdb3-data` and `docker_postgres-data`. The earlier `docker/` stack created those names, and the move to `docker/server/` adopted them instead of copying, so the existing VM kept its full history. On a fresh server the two volumes do not exist yet:

```bash
docker volume create docker_influxdb3-data docker_postgres-data
```

### InfluxDB token bootstrap (once)

The server InfluxDB runs with authentication, and no token exists on the very first start:

```bash
docker compose up -d influxdb          # the healthcheck stays red at first: expected
docker exec occupi-influxdb3 influxdb3 create token --admin
# put the apiv3_... token into .env as INFLUXDB_TOKEN
docker compose up -d --build           # the rest of the stack with a valid token
```

The backend uses that token for writes, queries, and creating the last caches; Grafana uses it for the FlightSQL datasource. The healthcheck sends the token too, so after changing it in `.env`, remember `docker compose up -d influxdb`.

### The InfluxDB resource cap

`docker/server/compose.yml` caps InfluxDB at 0.5 CPU and 2 GiB. An unbounded "latest per room" read on the single-core VM once pinned the CPU and took the whole machine down, SSH included (#273). The backend time-bounds that query now, but the cap stays as a backstop, because InfluxDB 3 Core keeps running a query after the client disconnects.

Auto-deploy only recreates `backend` and `frontend`, so a deploy never applies the cap. Apply it once by hand:

```bash
cd docker/server
docker compose up -d influxdb
docker inspect occupi-influxdb3 -f 'nanocpus={{.HostConfig.NanoCpus}} mem={{.HostConfig.Memory}}'
```

## Automatic deploy

A systemd timer runs `deploy/auto-deploy.sh` every five minutes, so a merge to `develop` reaches production on its own within roughly five to ten minutes including the build.

```
auto-deploy.sh              the deploy logic, runs from the repo
occupi-autodeploy.service   one-shot unit that runs the script
occupi-autodeploy.timer     fires the service every 5 minutes
```

> **Prerequisite: a swap file.** An on-server build once exhausted the swapless VM's RAM and took the box down (#140). Before the first build-based deploy:
>
> ```bash
> fallocate -l 2G /swapfile && chmod 600 /swapfile
> mkswap /swapfile && swapon /swapfile
> echo '/swapfile none swap sw 0 0' >> /etc/fstab   # survive reboots
> ```

Each run:

1. **Fetches** `origin/develop` and compares commits. Nothing new and both services running ends the run there, which makes the five-minute tick cheap.
2. **Fast-forwards the repo**, bringing the compose files, the sources, and the script itself. A diverged checkout makes it skip rather than force anything.
3. **Builds from source, one service at a time** (`backend`, then `frontend`). Serial on purpose: the single-core host must never run two builds at once.
4. **Recreates and health-gates** each service (`backend` against `/v3/api-docs`, `frontend` against `/`), up to about two minutes each. On failure it resets to the last good commit, rebuilds, and records the bad commit so it is not retried until `develop` moves past it.
5. **Prunes** dangling and unused images older than 14 days, since source builds leave layers behind on every run.

Infrastructure (postgres, keycloak, influxdb, grafana) is never touched: pinned versions, updated by hand. A `flock` keeps one run at a time.

### Install (once, as root)

```bash
cd /home/Elhan/Occupi
git pull --ff-only

cp deploy/occupi-autodeploy.service deploy/occupi-autodeploy.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now occupi-autodeploy.timer
```

### Operate

```bash
systemctl list-timers occupi-autodeploy.timer     # when does it next run?
journalctl -u occupi-autodeploy -n 100 --no-pager # recent deploy logs
systemctl start occupi-autodeploy.service         # deploy now

systemctl stop occupi-autodeploy.timer            # pause automatic deploys
systemctl start occupi-autodeploy.timer           # resume
```

The script runs straight from the repo, so changing the deploy logic is a Git push. Only a change to the timer schedule needs the unit files copied to the server again. `REPO_DIR` and `BRANCH` are env-overridable for non-standard hosts.

### Manual deploy

```bash
cd /home/Elhan/Occupi && git pull --ff-only
cd docker/server
docker compose build backend && docker compose build frontend
docker compose up -d
```

Build the two services in sequence, as the script does. A parallel build is what killed the host once.

## Host Nginx

Install the versioned config once:

```bash
sudo cp deploy/nginx/occupi.conf /etc/nginx/sites-available/occupi
sudo ln -sf /etc/nginx/sites-available/occupi /etc/nginx/sites-enabled/occupi
sudo nginx -t && sudo systemctl reload nginx
```

It redirects port 80 to HTTPS, terminates TLS, forwards the `X-Forwarded-*` headers, and upgrades the `/ws` connection for the WebSocket with a one-hour read timeout.

## Keycloak on the server

The realm import (`keycloak/realm-server.json`) only runs against an empty Keycloak database. On the existing VM the realm already lives in PostgreSQL, so that file never takes effect there and changes go through the admin console. For a fresh server, Keycloak substitutes the `${OCCUPI_PUBLIC_URL}` placeholders during import, verified against 26.2.

Accounts come from the HdM LDAP federation, which is read-only, and self-registration is off. Admin rights are a realm role assigned per account under Realm occupi, Users, Role mapping.

## Grafana

Grafana listens on `127.0.0.1:3001` and is not routed through Nginx. Reach it over an SSH tunnel:

```bash
ssh -L 3001:127.0.0.1:3001 <server>   # then http://localhost:3001
```

The FlightSQL datasource (with the token) and the "OccuPi — Raumbelegung" dashboard are provisioned from `docker/shared/grafana/`.

## Demo data seed

`deploy/seed-demo-data.py` writes eight weeks of shaped occupancy history straight into the server's InfluxDB and PostgreSQL, so the dashboard demo shows every edge case (over-capacity, empty room, stale timestamp, chart gaps, downsampling). InfluxDB and PostgreSQL publish no host ports, so the script drives them through `docker exec` and runs on the host as root:

```bash
python3 /home/Elhan/Occupi/deploy/seed-demo-data.py   # takes 2 to 3 minutes
```

Re-run it before every demo. The shaped last values age out of the seven-day lookback window, and a stale "Aktualisiert" column then looks broken on every room instead of the one room built to show it. Each run drops and reseeds the whole table, so repeating it is safe. The `metrics` table stays untouched, since the live sensors keep filling it. Details are in `deploy/README.md`.

## Bring-up checklist

1. `git pull --ff-only` in `/home/Elhan/Occupi`.
2. Fill `docker/server/.env` completely and verify with `docker compose config`.
3. Create the two data volumes if this is a fresh host.
4. Bootstrap the InfluxDB admin token and put it into `.env`.
5. `docker compose up -d --build`.
6. Install or reload the Nginx site.
7. Add the swap file, then install the auto-deploy timer.
8. Verify:
   - `https://occupi.mi.hdm-stuttgart.de/api/rooms` returns `401` (secured, no token).
   - `https://occupi.mi.hdm-stuttgart.de/auth/realms/occupi` returns `200`.
   - `https://occupi.mi.hdm-stuttgart.de/` loads the app.
9. Apply the InfluxDB resource cap once by hand.

## Hardening still open

Tracked in the Security Hardening milestone, summarized on [Roadmap & Known Issues](Roadmap-and-Known-Issues):

- The `/ws` ingestion endpoint is unauthenticated (#251), and inbound messages are not rate-limited (#252).
- JPA runs `ddl-auto=update`; move to `validate` plus Flyway migrations (#261).
- Make the secured profile the default so `dev` must be explicit (#151).
- Run the backend container as a non-root user (#152).
- Add Nginx security headers and pin TLS protocols (#187, #262).
- Switch the frontend login from the password grant to Authorization Code with PKCE (#254).
