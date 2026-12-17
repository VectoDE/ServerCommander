# Follow-up to #53: Go toolchain 1.27.5 (browser/owner step)

Marked follow-up for pull request #53
(`fix(ftp): FTP-Befehlsinjektion durch CR/LF in Pfaden verhindern (#49)`),
whose remaining unchecked tasks are a green `build` check and the merge.
Both are blocked by one line that the current GitHub App integration cannot
write (no `workflows` permission, push returns
`403 Resource not accessible by integration`).

## Evidence

- All CI steps pass locally with Go 1.27.4 except the last one:
  `go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 ./...` reports
  `GO-2026-7038` in `encoding/json@go1.27.4`, fixed in `go1.27.5`
  (traces: `src/services/config/secrets.go`).
- With Go 1.27.5 locally: vet, build (Linux and Windows) and tests pass,
  govulncheck reports no vulnerabilities.
- A `toolchain go1.27.5` directive in `go.mod` does not help because
  `actions/setup-go` exports `GOTOOLCHAIN=local`.
- Full evidence is in the #53 comment
  https://github.com/VectoDE/ServerCommander/pull/53#issuecomment-7792814095

## Exact change (owner/browser, one line)

In `.github/workflows/main.yml`, in the `Set up Go` step:

```diff
-          go-version: '1.27.4'
+          go-version: '1.27.5'
```

Apply it on the #53 branch `fix/ftp-crlf-injection-49` (or on `main`, then
update the #53 branch). After that the `build` check should turn green,
#53 can be merged, and #49 can be closed with the merge linked. This
follow-up document can then be removed again.
