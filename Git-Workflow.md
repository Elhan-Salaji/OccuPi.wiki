# Git Workflow

One convention runs the repository: every change is traceable from an issue, through a branch, to a commit, to a pull request. A CI check enforces the part that machines can check. This page is the contract, and `CONTRIBUTING.md` in the repository is its short form.

## Branching

```mermaid
gitGraph
    commit id: "develop"
    branch feature/sensor-registry-#310
    commit id: "add: registry entity"
    commit id: "add: claim resolution"
    checkout develop
    merge feature/sensor-registry-#310 tag: "PR #325"
    commit id: "next work"
```

- **`develop`** is the integration branch and the repository default. Branches start here and merge back here.
- **`type/short-description-#issue`** holds the work for one issue. The prefix matches the kind of change, so branch listings read like the commit log: `feature/sensor-registry-#310`, `fix/keycloak-master-ssl-local-#333`, `refactor/docker-server-stack-#314`, `docs/adrs-readme-runbook-#321`, `chore/remove-legacy-compose-#318`.
- **`main`** takes release merges from `develop` only, each with a SemVer tag and a cut CHANGELOG section. It is protected and needs a pull request plus a passing commit check.

## Branching rules

The team learned these the hard way, so they are written down rather than assumed.

- **Branches come from `develop` only, and merges go back to `develop` only.** No branches off feature branches, no merges between feature branches.
- When a topic builds on a still-open pull request, wait for that one to merge, then branch fresh from `develop`. One stacked chain cost the team a history rewrite, which is why stacked pull requests are avoided.
- If a chain is ever unavoidable, merge strictly bottom-up and **delete each base branch right after its merge**. GitHub retargets the next pull request to `develop` on its own only once the base branch is gone.

## The flow for one change

1. **Open an issue** with objective, tasks, and acceptance criteria. Add labels and assign yourself. No branch without an issue number.
2. **Branch** off `develop`: `type/short-description-#issue`.
3. **Commit in small steps and push each one before making the next.** Commit, push, commit, push. Piling up local commits and pushing them as a batch defeats the point.
4. **Open a pull request** into `develop` with `Closes #<issue>` in the body. Set labels and assignee, and tick the issue's task boxes as you go.
5. **Merge after review** with a merge commit. No squash, no rebase: the individual commits are part of the history.

One issue and one pull request per logical change keeps reviews small and history legible.

## Commit messages

Every commit follows:

```
<type>: <description> #<issue>
```

Example: `add: rooms list page with occupancy table #46`.

**Allowed types:** `add`, `update`, `build`, `fix`, `feat`, `chore`, `test`, `docs`, `refactor`, `style`, `remove`, `revert`, `release`, `init`.

A GitHub Actions job runs `.github/scripts/check_commits.py` on every push outside `main` and fails the build on a message that breaks the format. Merge commits, reverts, and the initial commit are exempt. Malformed history gets caught before review, not after.

## Before you open a pull request

Run the checks for the areas you touched. CI runs all of them anyway, and a red pipeline blocks the merge.

```bash
cd backend && ./mvnw test                    # backend
cd frontend && npm run lint && npm run build # frontend
cd raspberry && python -m pytest             # Pi sender
cd docker/local/mock && python -m pytest     # mock fleet
```

Then check the pull request itself:

- [ ] One logical change, linked to its issue with `Closes #<issue>`.
- [ ] Branch named `type/short-description-#issue`, based on `develop`.
- [ ] Commits follow the format and were pushed one at a time.
- [ ] Tests added or updated for new behaviour; see [Testing](Testing).
- [ ] CHANGELOG updated under `[Unreleased]`, unless nothing user-visible changed.
- [ ] Labels and assignee set; issue task boxes ticked.

New here? [Local Development](Local-Development) gets your machine running and [Coding Guidelines](Coding-Guidelines) shows the conventions your code should match.

## Tags, versioning, and changelog

- **Tags** use SemVer (`vMAJOR.MINOR.PATCH`). `v0.0.1` marks an early retro-state; `v0.1.0` is the first full release, with backend, frontend, Keycloak auth, the Pi pipeline, and the containerized deployment live on the HdM server.
- **Changelog.** Maintain `CHANGELOG.md` with each pull request. User-visible changes go under `[Unreleased]` in the matching Keep a Changelog category (Added, Changed, Deprecated, Removed, Fixed, Security). A release cuts that section and tags it.

## Where decisions get written down

- **Repo-wide architecture decisions** go to `docs/adr/` as numbered ADRs. See [Architecture Decision Records](Architecture-Decision-Records).
- **Part-specific decisions** go to `backend/docs/decisions.md` and `raspberry/docs/decisions.md`, which link back to the ADRs.
- **Secrets** stay in git-ignored `.env` files (`docker/server/.env`, `raspberry/docker/.env`). `docker/local/.env` is committed on purpose and holds none.

## Conventions in short

| Item | Rule |
| :--- | :--- |
| Default branch | `develop` |
| Branch name | `type/short-description-#issue` |
| Commit format | `<type>: <description> #<issue>` |
| Push cadence | One commit at a time, pushed before the next |
| Pull request target | `develop` |
| Merge style | Merge commit, no squash, no rebase |
| `main` | Protected; release merges only, with a SemVer tag |
| Language | English in code, commits, issues, pull requests, and this wiki |
