# Releasing

Current state: releases are created **manually** from a tag. The last release
is `1.0.0` (2025-10-24) with binaries for Windows, Linux and macOS plus a ZIP
bundle.

## Version scheme

- Semantic Versioning `MAJOR.MINOR.PATCH`, tags without a `v` prefix
  (`1.0.0`). Keep the existing scheme unless the owner decides otherwise.
- Fixes and documentation: patch. New features: minor. Breaking changes:
  major.
- The history of versions is in [CHANGELOG.md](https://github.com/VectoDE/ServerCommander/blob/main/CHANGELOG.md).

## Checklist for a release

1. **Main is green:** all checks on `main` pass (`Go test & vet`,
   `Analyze (go)`, `Analyze (actions)`), see
   <https://github.com/VectoDE/ServerCommander/actions>.
2. **Update the changelog:** move `[Unreleased]` in `CHANGELOG.md` to
   `[X.Y.Z] - YYYY-MM-DD` and open a pull request.
3. **Test locally:**
   ```bash
   go mod verify
   go vet ./...
   go test ./...
   go run golang.org/x/vuln/cmd/govulncheck@latest ./...
   ```
4. **Build the binaries** (from the merge commit):
   ```bash
   for os in linux windows darwin; do
     GOOS=$os GOARCH=amd64 go build -o build/ServerCommander-$os-amd64 ./src
   done
   ```
   On Windows the asset name ends in `.exe`.
5. **Generate checksums and an SBOM** (optional but recommended):
   ```bash
   cd build && sha256sum ServerCommander-* > checksums.txt
   syft dir:. -o spdx-json=sbom.spdx.json
   ```
6. **Create the tag and release:**
   ```bash
   git tag -a X.Y.Z -m "ServerCommander X.Y.Z"
   git push origin X.Y.Z
   gh release create X.Y.Z build/ServerCommander-* build/checksums.txt \
     --title "ServerCommander X.Y.Z" --notes-file CHANGELOG-NOTES.md
   ```
7. **Verify:** `gh release view X.Y.Z --json assets` lists every file, and a
   downloaded checksum matches.

## Recommendation (open decision)

Automating the build from tags (a release workflow that compiles all
platforms, writes checksums and an SBOM and attaches them to the release)
would remove steps 4-6 from the manual path and make releases reproducible.
That change is a process decision for the owner and is documented in the
issue; until it is made, this checklist is the release procedure.
