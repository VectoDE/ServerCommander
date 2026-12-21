# ServerCommander Documentation

## Introduction

ServerCommander is a **cross-platform** terminal client for managing
**SSH, SFTP and FTP/FTPS** connections, transferring files and monitoring
system status.

This documentation covers:

- Installation & setup
- Configuration and stored files
- Supported protocols
- Commands and usage
- Security model and limits
- API reference

## Documentation Structure

| Section | Description |
|---------|-------------|
| [Installation](INSTALL.md) | How to install and build the application |
| [Usage](USAGE.md) | Interactive shell and command reference |
| [Protocols](PROTOCOLS.md) | SSH, SFTP, FTP/FTPS |
| [Configuration](CONFIGURATION.md) | Sessions, secrets, logs |
| [Security and limits](SECURITY.md) | Security model and known limits |
| [Integrations](INTEGRATIONS.md) | CodeQL, Dependabot, Snyk, SonarCloud |
| [API Reference](API.md) | Package structure and functions |
| [Themes](THEMES.md) | Customizing the console theme |
| [Folder Structure](FOLDERSTRUCTURE.md) | Project structure |
| [Releasing](RELEASING.md) | Version scheme and release checklist |
| [Changelog](https://github.com/VectoDE/ServerCommander/blob/main/CHANGELOG.md) | Version history |

## Quick Start

1. **Install prerequisites** (Go 1.26+, Git, SSH client).
2. **Build the project**:

   ```bash
   go build -o build/server-commander ./src
   ```

3. **Run the shell**:

   ```bash
   ./build/server-commander
   ```

4. **Create a session and connect**:

   ```text
   session add myserver
   connect myserver
   ```

For details see [USAGE](USAGE.md).

## Additional Resources

Official repository: [github.com/VectoDE/ServerCommander](https://github.com/VectoDE/ServerCommander)

License: [MIT License](https://github.com/VectoDE/ServerCommander/blob/main/LICENSE)
