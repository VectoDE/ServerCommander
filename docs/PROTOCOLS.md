# Supported protocols

ServerCommander knows three session protocols: `ssh`, `sftp` and `ftp`.
Each session stores one protocol, host, port, user name and authentication
method.

## SSH

- Use: interactive shell (`connect <alias>`) and one-off commands
  (`ssh exec <alias> <command>`).
- Implementation: ServerCommander verifies the host key against
  `~/.ssh/known_hosts` (unknown keys are shown with their fingerprint and
  must be confirmed) and then starts the system OpenSSH client with
  `StrictHostKeyChecking=yes`.
- Requires: an `ssh` client in `PATH` (OpenSSH on Linux/macOS, the optional
  OpenSSH client on Windows 10/11).
- Default port: 22.
- Authentication: password or private key. Passwords are never stored;
  they are asked for at connect time. Private keys are referenced by path.

## SFTP

- Use: list, upload and download files (`sftp list|upload|download`).
- Implementation: delegates to the system `sftp` client in batch mode with
  a temporary batch file that is removed afterwards.
- Requires: an `sftp` client in `PATH`. For password authentication the
  helper `sshpass` is used if it is installed; otherwise `sftp` asks for the
  password itself.
- Default port: 22.
- Authentication: password or private key, same rules as SSH.

## FTP / FTPS

- Use: list, upload and download files (`ftp list|upload|download`).
- Implementation: built-in passive-mode FTP client with optional explicit
  TLS (`AUTH TLS`, FTPS).
- Default port: 21.
- Authentication: user name and password (asked at connect time).
- TLS options per session:
  - `useTls`: enable explicit TLS.
  - `tlsCAFile`: custom CA certificate for private servers.
  - `skipTlsVerify`: disables certificate verification – only for test
    systems with self-signed certificates.
- Minimum TLS version is TLS 1.2; the server certificate is verified unless
  `skipTlsVerify` is set.

## Summary

| Protocol | Port default | Credentials stored | External tools |
|----------|--------------|--------------------|----------------|
| ssh      | 22           | no                 | `ssh` |
| sftp     | 22           | no                 | `sftp`, optional `sshpass` |
| ftp      | 21           | no                 | none (built-in client) |

Passwords are always entered at runtime; only session metadata is stored
(see [Configuration](CONFIGURATION.md)).
