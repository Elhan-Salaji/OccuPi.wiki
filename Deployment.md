# Deployment

OccuPi runs in production at `https://occupi.mi.hdm-stuttgart.de`. The server pulls prebuilt images and a systemd timer deploys them. This page covers the topology, the deploy commands, the one mistake that takes the site down, and the bring-up checklist.

## Server topology

```mermaid
flowchart TB
    internet(["Internet / HdM VPN"]) -->|"https :443"| nginx["Host Nginx\n(systemd, TLS)"]
    nginx -->|"/"| fe["frontend\n127.0.0.1:3000"]
    nginx -->|"/api, /ws"| be["backend\n127.0.0.1:8080"]
    nginx -->|"/auth"| kc["keycloak\n127.0.0.1:8180"]
    be --> influx[("influxdb\ninternal only")]
    be --> pg[("postgres\ninternal only")]
    kc --> pg
```

- **Host:** `occupi.mi.hdm-stuttgart.de`, repo at `/home/Elhan/Occupi`, a Proxmox LXC container (8 GB RAM, no swap).
- **Host Nginx** runs as a systemd service (not in Compose), terminates TLS with a Let's Encrypt certificate, and routes by path: `/` to the frontend, `/api` and `/ws` to the backend, `/auth` to Keycloak.
- The backend, frontend, and Keycloak bind `127.0.0.1` only, so only the host Nginx reaches them. InfluxDB and PostgreSQL get no host port at all.

## Compose overlays

Production combines the base with the prod overlay:

```
docker-compose.yml        base: services + internal network, no host ports, GHCR images
docker-compose.prod.yml   server: prod profile, 127.0.0.1 ports, Keycloak under /auth
```

The prod overlay sets the backend to the **prod** profile (JWT required), caps its heap at 512 MB, runs Keycloak with `start`, `KC_HOSTNAME`, and `KC_HTTP_RELATIVE_PATH=/auth`, and publishes only backend, frontend, and Keycloak on localhost. The local overlay (`docker-compose.override.yml`) is never used on the server.

## Deploying

The server **pulls** images and never builds.

```bash
cd /home/Elhan/Occupi && git pull
cd docker
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

> **Do not run `docker compose up --build` on the server.** Without the explicit `-f` pair, Compose auto-loads `docker-compose.override.yml`, which (1) runs a Maven build on the box, which once exhausted the swapless VM's RAM and froze the host, and (2) bakes the frontend with `localhost` URLs and runs the backend in the dev profile, so login breaks. Always deploy with the explicit base plus prod files and `pull`, never `--build`.

A fresh `docker/.env` is required (it is git-ignored, so it is not in the clone). At minimum set `POSTGRES_PASSWORD`, `KEYCLOAK_ADMIN_PASSWORD`, and `KC_HOSTNAME=occupi.mi.hdm-stuttgart.de`.

## Automatic deploy

A systemd timer runs the deploy every five minutes, so a merge to `develop` reaches production on its own once CI has built the image. The units live in `deploy/`:

```
auto-deploy.sh              the deploy logic, runs from the repo
occupi-autodeploy.service   one-shot unit that runs the script
occupi-autodeploy.timer     fires the service every 5 minutes
```

Each run fast-forwards the repo, pulls the latest images, recreates only the services whose image changed, health-gates each one with a rollback if it does not return `200` within about two minutes, and prunes old images. The data stores are left untouched. Operate it with:

```bash
systemctl list-timers occupi-autodeploy.timer        # next run
journalctl -u occupi-autodeploy -n 100 --no-pager    # recent logs
systemctl start occupi-autodeploy.service            # deploy now
systemctl stop occupi-autodeploy.timer               # pause automatic deploys
```

The deploy script runs straight from the repo, so changing it is a Git push. Only changing the timer schedule needs a server-side re-copy of the unit files. See [CI/CD](CI-CD).

## Host Nginx

The reverse proxy config is versioned at `deploy/nginx/occupi.conf`. Install it once:

```bash
sudo cp deploy/nginx/occupi.conf /etc/nginx/sites-available/occupi
sudo ln -sf /etc/nginx/sites-available/occupi /etc/nginx/sites-enabled/occupi
sudo nginx -t && sudo systemctl reload nginx
```

It terminates TLS, forwards `X-Forwarded-*`, and upgrades the `/ws` connection for the WebSocket.

## Bring-up checklist

1. `git pull` in `/home/Elhan/Occupi`.
2. Ensure `docker/.env` holds the real secrets and `KC_HOSTNAME`.
3. `docker compose -f docker-compose.yml -f docker-compose.prod.yml pull && ... up -d`.
4. Install or reload the Nginx site.
5. Install the auto-deploy timer if it is not already enabled.
6. Verify:
   - `https://occupi.mi.hdm-stuttgart.de/api/rooms` returns `401` (secured, no token).
   - `https://occupi.mi.hdm-stuttgart.de/auth/realms/occupi` returns `200`.
   - `https://occupi.mi.hdm-stuttgart.de/` loads the app.

## Hardening still open

Tracked on [Roadmap & Known Issues](Roadmap-and-Known-Issues):

- InfluxDB runs `--without-auth` (network-isolated, but token auth is the goal).
- The backend uses JPA `ddl-auto=update`; move to Flyway migrations.
- The `/ws` ingestion endpoint is unauthenticated; add a Pi token.
- Make the secured profile the default so dev must be explicit (#151).
- Run the backend container as a non-root user (#152).
