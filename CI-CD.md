# CI/CD

Four GitHub Actions workflows guard quality on every change. A systemd timer on the server turns a merge into a running deployment. The whole chain runs without anyone touching the production box.

## The pipeline at a glance

```mermaid
flowchart TB
    pr["Pull request to develop"] --> checks
    subgraph checks["On push / PR"]
        bt["Backend CI\n./mvnw test"]
        ft["Frontend CI\nlint + build"]
        pt["Python CI\npytest"]
        cc["Commit Check\nmessage format"]
    end
    checks --> merge["Merge to develop"]
    merge --> timer["Server systemd timer\nevery 5 min"]
    timer --> build["build backend, then frontend\nfrom source"]
    build --> deploy["recreate + health-gate\nrollback on red"]
    deploy --> live["https://occupi.mi.hdm-stuttgart.de"]
```

CI never builds a deployment artifact. It runs the tests and the lint, and the server builds from source on its own ([ADR 0004](Architecture-Decision-Records#adr-0004-the-server-builds-from-source)).

## Workflows

### Backend CI (`backend-ci.yml`)

- **Triggers on** push and pull request to `develop` or `main` that touch `backend/`.
- **Does** set up Java 21 (Temurin, Maven cache), run `./mvnw test`, and upload the Surefire reports as an artifact even when the run fails.
- **Why** the test suite is the gate for backend changes. A red build blocks the merge, so regressions stay out of `develop`.

### Frontend CI (`frontend-ci.yml`)

- **Triggers on** push and pull request to `develop` or `main` that touch `frontend/`.
- **Does** install with `npm ci` on Node 24, then `npm run lint` and `npm run build`.
- **Why** lint and a real production build catch type errors and broken imports before they reach the server.

### Python CI (`python-ci.yml`)

- **Triggers on** push and pull request to `develop` or `main` that touch `raspberry/` or `docker/local/mock/`.
- **Does** run two jobs on Python 3.12: `pytest` for the Pi sender from `raspberry/`, and `pytest` for the simulated fleet from `docker/local/mock/`.
- **Why** the Pi's identity validation and payload mapping, and the mock fleet the local stack depends on, are as easy to break as the Java code. Both got a test suite when the Pi became real-only (#317).

### Commit Check (`commit-check.yml`)

- **Triggers on** every push outside `main`.
- **Does** run `.github/scripts/check_commits.py` to validate each message against `<type>: <description> #<issue>`.
- **Why** it keeps history machine-readable and tied to issues, enforced rather than hoped for. See [Git Workflow](Git-Workflow).

## Deployment: the server builds

The server used to pull prebuilt images from GHCR, because an on-server Maven build had once exhausted the swapless VM's RAM and frozen the host. That flow is gone. Vite inlines the `VITE_*` URLs at build time, so a CI-built frontend image was locked to one hostname, and a server configurable through its `.env` was not possible that way. The `images.yml` workflow and the GHCR packages were removed with #321.

The original memory problem is answered directly instead: a swap file is a documented prerequisite, and the deploy script builds one service at a time.

A systemd timer (`deploy/occupi-autodeploy.timer`) runs every five minutes and calls `deploy/auto-deploy.sh`, which:

1. compares `origin/develop` against the checkout and exits early when nothing changed,
2. fast-forwards the repo, bringing the compose files, the sources, and the script itself,
3. builds `backend`, then `frontend`, serially, from `docker/server/compose.yml`,
4. recreates and health-gates each service, rolling back to the last good commit when a check stays red for about two minutes,
5. prunes dangling and old unused images, since source builds leave layers behind.

A merge to `develop` goes live on its own within roughly five to ten minutes, build included. A failed deploy rolls back and the site stays up, and the bad commit is recorded so the next tick does not retry it. The full operator guide is on [Deployment](Deployment).

## Why this shape

- **Fast feedback on every change.** Tests and lint run per area, so a frontend change does not wait on the Java suite.
- **One artifact source.** The server builds what the repo says at a given commit, so there is no digest drift between what CI produced and what runs.
- **Hands-off releases.** The timer removes the manual SSH step, and the health gate with rollback makes an automatic release safe on a machine nobody watches.

The cost of dropping the registry: a deploy takes minutes rather than seconds, and a rollback is a rebuild. The team accepted that in exchange for images that carry no baked-in hostname.
