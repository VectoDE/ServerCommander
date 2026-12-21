# Security and known limits

## Security model

- **No stored passwords.** `sessions.json` contains metadata only (alias,
  protocol, host, port, user name, auth method, key path, description).
- **Secrets in the OS keyring.** Sensitive session data goes to the native
  secret store (Windows Credential Manager, macOS Keychain, Linux Secret
  Service) via `go-keyring`. If no keyring is available, ServerCommander
  falls back to files under the config directory with mode `0600`.
- **Host key verification.** SSH host keys are checked against
  `~/.ssh/known_hosts`; unknown keys are shown with fingerprint before they
  are added. The system `ssh` client runs with `StrictHostKeyChecking=yes`.
- **TLS for FTP.** Explicit TLS (`AUTH TLS`) with TLS 1.2 as minimum,
  certificate verification against the system roots or a configured CA
  file, and host name verification.
- **Redacted logs.** Log messages are sanitized: passwords, tokens, private
  keys, authorization headers and session IDs are replaced before writing.
  Log files are created with mode `0600`.
- **No telemetry.** ServerCommander does not send data to any service.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting:
<https://github.com/VectoDE/ServerCommander/security/advisories/new>.
Do not open a public issue for an unfixed vulnerability. Details and the
history of findings are in [SECURITY_AUDIT.md](SECURITY_AUDIT.md).

## Known limits

- **Echoed password prompts.** The interactive shell shows typed characters
  when it asks for a password. Prefer key-based authentication or the system
  tools if hidden input matters.
- **External OpenSSH dependency.** SSH and SFTP use the installed `ssh` and
  `sftp` binaries; behavior and supported options depend on that version.
  Windows needs the optional OpenSSH client.
- **`sshpass` for SFTP passwords.** Without `sshpass`, `sftp` prompts for the
  password itself, which can interfere with the batch mode output.
- **Minimal FTP client.** Passive mode only, no resume, no directory
  creation or deletion, no recursive transfer, no implicit TLS. Explicit
  TLS is supported.
- **`skipTlsVerify`.** Disabling certificate checks is only meant for test
  systems; it removes protection against man-in-the-middle attacks.
- **Fallback secret storage is not encrypted.** When no OS keyring exists,
  secrets are protected by file permissions only.
- **Session file permissions.** `sessions.json` is written with `0600`, but
  everyone who can read your user profile can read metadata such as host
  names and user names.
