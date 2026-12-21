# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project
uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Branch cleanup workflow (deletes only provably merged branches) and a
  staged issue checklist guard.
- Documentation site content: protocols, security model and limits,
  integrations, corrected installation, usage and configuration guides.

### Changed

- Go version updated to 1.27.5 (CI and `go.mod` toolchain).
- Project structure and build configuration updated.
- Dependencies updated, including `golang.org/x/crypto` 0.59.0.

### Fixed

- FTP command injection through CR/LF characters in paths.
- Go CI (formatting, vet, build, tests, govulncheck) and module tidiness.

### Security

- Hardened host key verification against `known_hosts`.
- FTP/FTPS with explicit TLS, TLS 1.2 minimum, certificate and host name
  verification.
- Structured logging with redaction of passwords, tokens, private keys and
  session IDs.
- Secret storage via the OS keyring with a permission-restricted fallback.

## [1.0.0] - 2025-10-24

### Added

- First public release: interactive SSH, SFTP and FTP/FTPS client with saved
  sessions, file transfer and system monitor.
- Prebuilt binaries for Windows, Linux and macOS (plus a ZIP bundle).
