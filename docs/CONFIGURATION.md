# Configuration

ServerCommander stores its configuration as plain JSON files in the user
configuration directory. There is no YAML configuration file, no `--config`
flag and no environment variables to set.

## Configuration directory

The directory is `<user config dir>/servercommander` (created with mode
`0700`):

| OS | Path |
|----|------|
| Windows | `%AppData%\servercommander` |
| Linux | `~/.config/servercommander` (or `$XDG_CONFIG_HOME/servercommander`) |
| macOS | `~/Library/Application Support/servercommander` |

Layout:

```text
servercommander/
├── sessions.json        # session metadata (mode 0600)
├── logs/
│   └── servercommander.log
└── secrets/             # only if no OS keyring is available (mode 0600)
```

## Sessions (`sessions.json`)

Sessions are managed with the `session` command:

```text
session add <alias>        # create or update (guided prompts)
session list               # list all sessions
session show <alias>       # show one session
session remove <alias>     # delete one session
```

Aliases are case-insensitive and stored in lower case. The file has this
shape:

```json
{
  "sessions": {
    "myserver": {
      "alias": "myserver",
      "protocol": "ssh",
      "host": "example.org",
      "port": 22,
      "username": "alice",
      "authMethod": "private_key",
      "keyPath": "C:\\Users\\alice\\.ssh\\id_ed25519",
      "requiresPass": false,
      "description": "Test server",
      "createdAt": "2026-12-21T10:00:00Z",
      "updatedAt": "2026-12-21T10:00:00Z"
    }
  }
}
```

Fields:

| Field | Meaning |
|-------|---------|
| `alias` | Unique, lower-case identifier |
| `protocol` | `ssh`, `sftp` or `ftp` |
| `host`, `port`, `username` | Connection target |
| `authMethod` | `password` or `private_key` |
| `keyPath` | Path to the private key (only for `private_key`) |
| `useTls`, `skipTlsVerify`, `tlsCAFile` | FTP/FTPS TLS options |
| `description` | Free text |
| `requiresPass` | Whether a password is asked at connect time |
| `createdAt`, `updatedAt` | UTC timestamps |

**Passwords are never written to this file.**

## Secrets

Sensitive values (key passphrase, custom CA content, key path) are stored in
the OS keyring:

- Windows: Credential Manager
- macOS: Keychain
- Linux: Secret Service (GNOME Keyring, KWallet, …)

If no keyring is available (for example on a headless server), they are
written to `secrets/<alias>.secret` with mode `0600` instead. That fallback
is protected by file permissions only, not encrypted.

## Logs

Structured logs are appended to
`<config dir>/servercommander/logs/servercommander.log` (mode `0600`).
Messages are sanitized: passwords, tokens, private keys, authorization
headers and session IDs are redacted before they are written.

## Backup and cleanup

- Back up `sessions.json` if you want to keep your session list; do not
  copy secrets to untrusted machines.
- To reset, exit ServerCommander and delete the configuration directory.
- Uninstalling: remove the binary and the configuration directory (see
  [Installation](INSTALL.md)).
