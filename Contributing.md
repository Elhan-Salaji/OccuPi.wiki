# Contributing

How to work on OccuPi so your change lands cleanly. The short version: one issue, one branch, small commits pushed one at a time, a pull request into `develop`. The detail is below, in `CONTRIBUTING.md` in the repository, and on the [Git Workflow](Git-Workflow) page.

## Before you start

- Set up your machine with [Getting Started](Getting-Started) and [Local Development](Local-Development).
- Skim the [Coding Guidelines](Coding-Guidelines) so your code matches the rest.
- Everything (code, comments, commits, issues, pull requests) is written in English.

## The workflow

1. **Open an issue** with objective, tasks, and acceptance criteria. Add labels and assign yourself. No branch without an issue number.
2. **Branch** off `develop`: `type/short-description-#issue`, for example `feature/sensor-registry-#310` or `fix/admin-panel-responsive-#305`.
3. **Commit in small steps and push each one before making the next.** Commit, push, commit, push, rather than a batch at the end.
4. **Open a pull request** into `develop` with `Closes #<issue>` in the body. Set labels and the assignee.
5. **Merge after review** with a merge commit. No squash and no rebase: the individual commits stay in the history.

## Branching rules

- Branches come from `develop` only, and merges go back to `develop` only. No branches off feature branches, no merges between feature branches.
- When your topic builds on a still-open pull request, wait for it to merge and then branch fresh from `develop`. A stacked chain once cost the team a history rewrite.
- If a chain is unavoidable, merge bottom-up and delete each base branch right after its merge, so GitHub retargets the next pull request to `develop`.
- `main` takes release merges from `develop` only, with a SemVer tag and a cut CHANGELOG section.

## Commit messages

Every commit follows `<type>: <description> #<issue>`, for example `fix: align frontend Room type with backend DTOs #133`. A CI job rejects messages that break the format.

**Types:** `add`, `update`, `build`, `fix`, `feat`, `chore`, `test`, `docs`, `refactor`, `style`, `remove`, `revert`, `release`, `init`.

## Tests and checks

- Backend: run `./mvnw test` from `backend/` before opening a pull request. New behaviour needs tests; see [Testing](Testing).
- Frontend: `npm run lint` and `npm run build` must pass.
- Python: `python -m pytest` in `raspberry/` and in `docker/local/mock/` when you touch either.
- CI runs all of this on every push and pull request. A red pipeline blocks the merge. See [CI/CD](CI-CD).

## What to write down

- **CHANGELOG** with each pull request: user-visible changes go under `[Unreleased]` in the matching Keep a Changelog category.
- **ADRs** in `docs/adr/` for repo-wide architecture decisions; `backend/docs/decisions.md` and `raspberry/docs/decisions.md` for part-specific ones.
- **Secrets** stay in git-ignored `.env` files (`docker/server/.env`, `raspberry/docker/.env`). `docker/local/.env` is committed on purpose and contains none, so never put a real credential there.

## Pull request checklist

- [ ] One logical change, linked to its issue with `Closes #<issue>`.
- [ ] Branch named `type/short-description-#issue`, based on `develop`.
- [ ] Commits follow the `<type>: <description> #<issue>` format and were pushed one at a time.
- [ ] Tests added or updated, and the suite passes locally.
- [ ] Lint and build pass.
- [ ] CHANGELOG updated under `[Unreleased]`.
- [ ] Labels and assignee set; issue task boxes ticked.

## Where things live

| Area | Path | Guide |
| :--- | :--- | :--- |
| Backend | `backend/` | [Architecture](Architecture), [Coding Guidelines](Coding-Guidelines) |
| Frontend | `frontend/` | [Architecture](Architecture) |
| Edge / sensor | `raspberry/` | [Hardware & Sensor Setup](Hardware-Setup) |
| Local stack | `docker/local/` | [Local Development](Local-Development) |
| Server stack | `docker/server/` | [Deployment](Deployment) |
| Deploy / CI | `deploy/`, `.github/` | [Deployment](Deployment), [CI/CD](CI-CD) |
| Decisions | `docs/adr/` | [Architecture Decision Records](Architecture-Decision-Records) |
