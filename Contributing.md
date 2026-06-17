# Contributing

How to work on OccuPi so your change lands cleanly. The short version: one issue, one branch, small commits, a pull request into `develop`. The detail is below and on the [Git Workflow](Git-Workflow) page.

## Before you start

- Set up your machine with [Getting Started](Getting-Started) and [Local Development](Local-Development).
- Skim the [Coding Guidelines](Coding-Guidelines) so your code matches the rest.
- Everything (code, comments, commits, issues, pull requests) is written in English.

## The workflow

1. **Open an issue** for the change. Add labels and assign yourself.
2. **Branch** off `develop`: `feature/<slug>-#<issue>`. Use the `feature/` prefix even for a fix or a chore.
3. **Commit** in small steps and push after each commit.
4. **Open a pull request** into `develop` with `Closes #<issue>` in the body. Set labels and the assignee.
5. **Get it merged** after review, then move to the next issue.

`main` is protected: it takes a pull request plus a passing commit check, and it holds the tagged retro-state. Do not push to it.

## Commit messages

Every commit follows `<type>: <description> #<issue>`, for example `fix: align frontend Room type with backend DTOs #133`. A CI job rejects messages that break the format.

**Types:** `add`, `update`, `build`, `fix`, `feat`, `chore`, `test`, `docs`, `refactor`, `style`, `remove`, `revert`, `release`, `init`.

## Tests and checks

- Backend: run `./mvnw test` from `backend/` before opening a pull request. New behaviour needs tests; see [Testing](Testing).
- Frontend: `npm run lint` and `npm run build` must pass.
- CI runs all of this on every push and pull request. A red pipeline blocks the merge. See [CI/CD](CI-CD).

## Pull request checklist

- [ ] One logical change, linked to its issue with `Closes #<issue>`.
- [ ] Branch named `feature/<slug>-#<issue>`, based on `develop`.
- [ ] Commits follow the `<type>: <description> #<issue>` format.
- [ ] Tests added or updated, and the suite passes locally.
- [ ] Lint and build pass.
- [ ] Labels and assignee set; issue task boxes ticked.

## Where things live

| Area | Path | Guide |
| :--- | :--- | :--- |
| Backend | `backend/` | [Architecture](Architecture), [Coding Guidelines](Coding-Guidelines) |
| Frontend | `frontend/` | [Architecture](Architecture) |
| Edge / sensor | `raspberry/` | [Hardware & Sensor Setup](Hardware-Setup) |
| Containers | `docker/` | [Local Development](Local-Development), [Deployment](Deployment) |
| Deploy / CI | `deploy/`, `.github/` | [Deployment](Deployment), [CI/CD](CI-CD) |
