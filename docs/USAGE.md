# Usage

ServerCommander is an interactive shell. Start the binary and type commands
at the prompt; `help` lists everything, `exit` shuts down cleanly.

```bash
./build/server-commander
```

## Sessions

A session stores protocol, host, port, user name and authentication method
under an alias. Passwords are asked at connect time and never stored.

```text
session add <alias>       # create or update (guided prompts)
session list              # show all sessions
session show <alias>      # show one session
session remove <alias>    # delete a session
```

During `session add` you choose:

- Protocol: `ssh`, `sftp` or `ftp`
- Host, port (default 22 for SSH/SFTP, 21 for FTP), user name
- Authentication: `password` or `private_key`
- For FTP: whether to use TLS and optional CA file / skip verification

## SSH

```text
connect <alias>              # interactive SSH shell
ssh connect <alias>          # same, explicit
ssh exec <alias> <command>    # run one command and print output
```

Host keys are verified against `~/.ssh/known_hosts`; a new key is shown with
its fingerprint and must be confirmed. The interactive shell is the system
OpenSSH client.

## SFTP

```text
sftp list <alias> [remote-path]
sftp upload <alias> <local> <remote>
sftp download <alias> <remote> <local>
```

Only for sessions with protocol `sftp`. Uses the system `sftp` client; with
`sshpass` installed, password authentication runs without an extra prompt.

## FTP / FTPS

```text
ftp list <alias> [remote-path]
ftp upload <alias> <local> <remote>
ftp download <alias> <remote> <local>
```

Only for sessions with protocol `ftp`. The built-in client works in passive
mode; enable TLS in the session for FTPS (`AUTH TLS`).

## System monitor

```text
htop
```

Starts `htop` with the ServerCommander color theme. On Windows without
`htop` a PowerShell process monitor is shown instead; press `Ctrl+C` to
return.

## Other commands

| Command | Effect |
|---------|--------|
| `help` | Print the command catalog |
| `clear` | Clear the console and reprint the banner |
| `exit` | Flush logs and shut down |

## Notes

- Password prompts are echoed (see [Security and limits](SECURITY.md)).
- All file paths can be relative to the current working directory.
- More background: [Protocols](PROTOCOLS.md), [Configuration](CONFIGURATION.md).
