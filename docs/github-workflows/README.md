# GitHub workflows

## Active workflows

These workflows live under `.github/workflows/` and are active:

- `main.yml` — Go CI (vet, build Linux/Windows, tests, govulncheck),
  pinned to Go 1.27.5.
- `branch-cleanup.yml` — deletes only provably merged branches (merged PR
  in this repo + branch tip unchanged since merge). Never deletes `main`,
  the default branch, protected branches, branches with an open PR, or
  unmerged branches. Runs when a pull request is closed, weekly, and via
  manual dispatch (`workflow_dispatch`) with a `dry_run` input
  (default: `true`, list only; set to `false` to delete).

## Staged workflow (owner activation required)

The connected GitHub App installation has no `workflows` permission
(creating `.github/workflows/*.yml` via the connector returns
`403 Resource not accessible by integration`), so this workflow file is
delivered here instead of under `.github/workflows/`.

Owner: either grant the app the Workflows permission, or move the file
below to `.github/workflows/` (same filename) in the GitHub web UI.
Until then this automation is **not active**.

- `issue-checklist-guard.yml` — reopens closed issues that still contain
  unchecked task-list items or open sub-issues (on close + daily sweep).
  Also supports manual dispatch (`workflow_dispatch`) once activated.
