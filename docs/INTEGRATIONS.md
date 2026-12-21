# Integrations

This repository uses several GitHub integrations. Status as of 2026-12-21.

## CodeQL

- Code scanning with the languages `go` and `actions`, run by GitHub's
  default setup. Check runs appear as `Analyze (go)` and `Analyze (actions)`.
- Results: <https://github.com/VectoDE/ServerCommander/security/code-scanning>

## Dependabot

- Dependabot version updates and security updates are enabled; alerts and
  automatic security fixes are configured in the repository settings.
- Alerts: <https://github.com/VectoDE/ServerCommander/security/dependabot>

## Snyk

- A Snyk webhook is installed since 2026-04-21 (events: push, pull request,
  issue comment, review comment, merge group).
- Check on 2026-12-21: the webhook is active, its URL is the Snyk-managed
  endpoint, and GitHub has recorded no deliveries yet (`last_response:
  unused`). There is therefore no evidence of a stale or failing URL, but
  also no delivery proof. To verify it end to end, check the Snyk dashboard
  or trigger a Snyk scan of the repository.

## SonarCloud

- SonarCloud Code Analysis runs on pull requests and on main. On 2026-12-21
  the analysis of the current main commit reported `failure`; the other
  checks were green. Investigate before requiring it as a merge check.

## Other automation

- Go CI (`Go test & vet`): `go mod verify`, `go mod tidy -diff`, gofmt, vet,
  build for Linux and Windows, tests, govulncheck.
- Branch Cleanup: deletes only branches with proof of a merged pull request.
- Secret scanning and push protection are enabled; private vulnerability
  reporting is available under
  <https://github.com/VectoDE/ServerCommander/security/advisories/new>.
