# Git Workflow

One convention runs the repository: every change is traceable from an issue, through a branch, to a commit, to a pull request. A CI check enforces the part that machines can check. This page is the contract.

## Branching

```mermaid
gitGraph
    commit id: "develop"
    branch feature/rooms-page-#46
    commit id: "add: table"
    commit id: "update: layout"
    checkout develop
    merge feature/rooms-page-#46 tag: "PR #148"
    commit id: "next work"
```

- **`develop`** is the integration branch and the repository default. Feature branches start here and merge back here.
- **`feature/<slug>-#<issue>`** holds the work for one issue. The `feature/` prefix is used for every change, including fixes and chores, so branch listings stay uniform. Example: `feature/auto-deploy-timer-#146`.
- **`main`** is protected. It needs a pull request plus a passing commit check, and it holds a tagged retro-state (`v0.0.1`) rather than tracking `develop`. Do not push to it directly.

## The flow for one change

1. **Open an issue** describing the change. Add labels and assign yourself.
2. **Branch** off `develop`: `feature/<slug>-#<issue>`.
3. **Commit** in small steps. Push after each commit rather than batching.
4. **Open a pull request** into `develop` with `Closes #<issue>` in the body. Set labels and assignee, and tick the issue's task boxes as you go.
5. **Merge** after review. Then start the next issue.

One issue and one pull request per logical change keeps reviews small and history legible.

## Commit messages

Every commit follows:

```
<type>: <description> #<issue>
```

Example: `add: rooms list page with occupancy table #46`.

**Allowed types:** `add`, `update`, `build`, `fix`, `feat`, `chore`, `test`, `docs`, `refactor`, `style`, `remove`, `revert`, `release`, `init`.

A GitHub Actions job runs `.github/scripts/check_commits.py` on every push outside `main` and fails the build on a message that breaks the format. Malformed history gets caught before review, not after.

## Issues and pull requests

- **Labels** classify each item: area (`backend`, `frontend`, `raspberry pi`, `database`), kind (`enhancement`, `documentation`), `priority::*`, and `difficulty::*`.
- **Assignee** is set on every issue and pull request.
- **Milestones** group issues into phases (Backend Core, Frontend Core Pages, System Integration & Go-Live, Dokumentation, and others). The [Roadmap & Known Issues](Roadmap-and-Known-Issues) page summarizes them.
- An **issue template** in `.github/ISSUE_TEMPLATE/` gives each issue a description and a task checklist.

## Tags, versioning, and changelog

- **Tags** use SemVer (`vMAJOR.MINOR.PATCH`). `v0.0.1` marks the early retro-state held on `main`.
- **Changelog.** Notable changes per version belong in the repository `CHANGELOG.md`, grouped as Added, Changed, Deprecated, Removed, Fixed, and Security.

## Conventions in short

| Item | Rule |
| :--- | :--- |
| Default branch | `develop` |
| Feature branch | `feature/<slug>-#<issue>` |
| Commit format | `<type>: <description> #<issue>` |
| Pull request target | `develop` |
| `main` | protected, PR + check required, holds `v0.0.1` |
| Language | English in code, commits, issues, pull requests, and this wiki |
