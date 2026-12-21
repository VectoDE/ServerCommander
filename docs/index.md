# ServerCommander Documentation

ServerCommander is a terminal client for managing remote servers over
**SSH**, **SFTP** and **FTP/FTPS** – with saved sessions, file transfer and a
colorized console.

## Start here

| Page | Content |
|------|---------|
| [Installation](INSTALL.md) | Prerequisites, download, build from source |
| [Usage](USAGE.md) | Interactive shell and all commands |
| [Protocols](PROTOCOLS.md) | SSH, SFTP, FTP/FTPS and what they require |
| [Configuration](CONFIGURATION.md) | Config directory, sessions, secrets, logs |
| [Security and limits](SECURITY.md) | Security model, known limits |
| [Integrations](INTEGRATIONS.md) | CodeQL, Dependabot, Snyk, SonarCloud |
| [API](API.md) | Internal package structure |
| [Themes](THEMES.md) | Customizing the console colors |
| [Folder structure](FOLDERSTRUCTURE.md) | Project layout |
| [Security audit](SECURITY_AUDIT.md) | Detailed audit notes |
| [Releasing](RELEASING.md) | Version scheme and release checklist |
| [Changelog](https://github.com/VectoDE/ServerCommander/blob/main/CHANGELOG.md) | Version history |

## Quick start

```bash
git clone https://github.com/VectoDE/ServerCommander.git
cd ServerCommander
go build -o build/server-commander ./src
./build/server-commander
```

Inside the shell:

```text
session add myserver
connect myserver
```

The repository's [README](../README.md) is the short overview, the
[Wiki](https://github.com/VectoDE/ServerCommander/wiki) collects longer notes.
