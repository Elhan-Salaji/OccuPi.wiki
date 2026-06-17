# CI/CD

Four GitHub Actions workflows guard quality and ship images. A systemd timer on the server turns a merge into a running deployment. The whole chain runs without anyone touching the production box.

## The pipeline at a glance

```mermaid
flowchart TB
    pr["Pull request → develop"] --> checks
    subgraph checks["On push / PR"]
        bt["Backend CI\n./mvnw test"]
        ft["Frontend CI\nlint + build"]
        cc["Commit Check\nmessage format"]
    end
    checks --> merge["Merge to develop"]
    merge --> img["Build & Push Images\nbackend + frontend → GHCR"]
    img --> ghcr[("GHCR\n:latest + :sha")]
    ghcr --> timer["Server systemd timer\nevery 5 min"]
    timer --> pull["pull changed images"]
    pull --> deploy["recreate + health-gate"]
    deploy --> live["https://occupi.mi.hdm-stuttgart.de"]
```

## Workflows

### Backend CI (`backend-ci.yml`)

- **Triggers on** push and pull request to `develop` or `main` that touch `backend/`.
- **Does** set up Java 21, run `./mvnw test`, and upload the Surefire reports.
- **Why** the test suite is the gate for backend changes. A red build blocks the merge, so regressions stay out of `develop`.

### Frontend CI (`frontend-ci.yml`)

- **Triggers on** push and pull request to `develop` or `main` that touch `frontend/`.
- **Does** install with `npm ci`, then `npm run lint` and `npm run build`.
- **Why** lint and a real production build catch type errors and broken imports before they reach an image.

### Commit Check (`commit-check.yml`)

- **Triggers on** every push outside `main`.
- **Does** run `.github/scripts/check_commits.py` to validate each message against `<type>: <description> #<issue>`.
- **Why** it keeps history machine-readable and tied to issues, enforced rather than hoped for. See [Git Workflow](Git-Workflow).

### Build & Push Images (`images.yml`)

- **Triggers on** push to `develop` that touches `backend/`, `frontend/`, `docker/`, or the workflow itself, plus manual dispatch.
- **Does** build the backend and frontend images with Buildx and GitHub Actions cache, then push each to GHCR as `:latest` and `:<commit-sha>`.
- **Why** the production VM is too small to build. Building in CI keeps the heavy work off the server. The frontend image bakes the production `VITE_*` URLs at build time, because Vite inlines them, so the GHCR frontend image already points at the public host. The GHCR packages are public, so the server pulls without a login.

## Deployment: build in CI, pull on the server

The server never builds. An on-server Maven build once exhausted the swapless VM's RAM and froze the host until a reboot. Since then the rule is firm: CI builds the image, the server pulls it.

A systemd timer (`deploy/occupi-autodeploy.timer`) runs every five minutes and calls a script (`deploy/auto-deploy.sh`) that:

1. fast-forwards the repo (`git pull --ff-only` on `develop`) so the compose files stay current,
2. pulls the latest backend and frontend images from GHCR,
3. recreates only the services whose image id changed, leaving the data stores alone,
4. health-gates each update and rolls back to the previous image if the new one does not return `200` within about two minutes,
5. prunes old images to reclaim disk.

A merge to `develop` goes live on its own within roughly five to ten minutes: CI builds the image, the next timer tick deploys it. A failed deploy rolls back and the site stays up. The full operator guide is on [Deployment](Deployment).

## Why this shape

- **Fast feedback, then a clean artifact.** Tests and lint run on every change; the image build runs after merge, off the critical path.
- **A small server stays responsive.** Pull plus restart is light work; the build runs on CI hardware.
- **Hands-off releases.** The timer removes the manual SSH step, and the health gate makes an automatic release safe.
