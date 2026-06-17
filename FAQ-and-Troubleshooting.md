# FAQ & Troubleshooting

Answers to the questions that come up most, grouped by where they bite. If something here points at a deeper page, follow the link.

## Login and access

**Login fails with "Keine Verbindung zu Keycloak".** The browser cannot reach Keycloak. Check that the stack is running and, against the HdM realm, that you are on the HdM network or VPN. For offline UI work, use the development bypass in the frontend ([Local Development](Local-Development#local-login-bypass)).

**Login page loads but rejects my credentials.** Keycloak federates the HdM LDAP, so you need a valid HdM account. An `invalid_grant` response means the username or password is wrong.

**`GET /api/...` returns `401`.** That is correct in the prod profile without a token. In local development the backend runs the open dev profile, so the API answers without auth. See [API Reference](API-Reference#base-url-and-authentication).

**The browser WebSocket will not connect.** Browsers use the SockJS endpoint `/ws/occupancy`; the raw `/ws` endpoint is for the Pi and native clients. Allowed origins are `localhost` and the production host.

## Data and the dashboard

**The dashboard shows no occupancy.** No measurements have arrived yet. Start the Pi sender in mock mode (`USE_MOCK = True` in `raspberry/main.py`) to stream generated data, then check `GET /api/occupancy/all`. With a real sensor, confirm the serial ports in `config.py` ([Hardware & Sensor Setup](Hardware-Setup)).

**The forecast is empty or low-confidence.** The forecast uses weighted historical averages, so it needs several weeks of data before `confidence` rises. An empty result on fresh data is expected, not a bug.

## Local development

**A port is already in use.** The local stack publishes backend `:8080`, frontend `:3000`, Keycloak `:8180`, InfluxDB `:8181`, and PostgreSQL `:5432`. Stop whatever else holds the port, or change the mapping. The full table is on [Local Development](Local-Development#ports).

**The Testcontainers integration test fails or is skipped.** It needs a running Docker host and is skipped when none is present. On a Colima host, set the Docker socket and API-version hints from [Testing](Testing#running-the-tests).

**The Keycloak container reports "unhealthy" in prod.** The prod overlay sets `KC_HTTP_MANAGEMENT_RELATIVE_PATH: "/"`. Without it, the `/auth` path also moves the health endpoint and the healthcheck fails, which blocks the backend's `depends_on`.

## Deployment

**After a deploy the site is down or login is broken.** Almost always the `up --build` footgun. Running plain `docker compose up --build` on the server loads the local overlay, which bakes the frontend with `localhost` URLs, runs the backend in the dev profile, and builds on the box. Deploy with the explicit pair and `pull` instead:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

See [Deployment](Deployment).

**The server froze during a deploy.** An on-server Maven build exhausted the swapless VM's RAM. The server never builds; it pulls prebuilt images from GHCR. See [CI/CD](CI-CD).

**Swagger UI returns 404 in production.** It is served by the backend directly and reachable only in local development. The production Nginx proxies only `/api`, `/ws`, and `/auth`.

## CI/CD and operations

**How long until my merge is live?** Roughly five to ten minutes: CI builds the image, and the auto-deploy timer picks it up on the next tick.

**Deploy now, or pause automatic deploys.**

```bash
systemctl start occupi-autodeploy.service     # deploy now
systemctl stop occupi-autodeploy.timer        # pause
systemctl start occupi-autodeploy.timer       # resume
```

**Where are the logs?**

```bash
journalctl -u occupi-autodeploy -n 100 --no-pager      # deploy logs
docker compose -f docker-compose.yml -f docker-compose.prod.yml logs <service>
```
