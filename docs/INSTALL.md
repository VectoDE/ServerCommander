# Installation

## Prerequisites

- **Go 1.26 or newer** for building from source (see `go.mod`; the module
  pins toolchain 1.27.5) → <https://go.dev/doc/install>
- **Git** for cloning the repository
- **OpenSSH client** (`ssh`, `sftp`) for SSH/SFTP features – preinstalled on
  Linux/macOS, optional feature on Windows 10/11
- **`sshpass`** (optional) if you want SFTP password authentication without
  an interactive prompt

## Install from a release

Precompiled binaries are attached to the
[GitHub Releases](https://github.com/VectoDE/ServerCommander/releases).
For release `1.0.0` these are:

- `ServerCommander-windows-amd64.exe`
- `ServerCommander-linux-amd64`
- `ServerCommander-darwin-amd64`
- `ServerCommander-v1.0.0.zip` (all files)

Asset names can change between releases; check the release page.

### Linux / macOS

```bash
curl -LO https://github.com/VectoDE/ServerCommander/releases/latest/download/ServerCommander-linux-amd64
chmod +x ServerCommander-linux-amd64
sudo mv ServerCommander-linux-amd64 /usr/local/bin/server-commander
```

### Windows

1. Download `ServerCommander-windows-amd64.exe` from the latest release.
2. Move it to a folder in your `PATH` (for example
   `C:\Program Files\ServerCommander`) and rename it to
   `ServerCommander.exe`.
3. Run it from `cmd` or PowerShell:

   ```powershell
   ServerCommander.exe
   ```

There is no Homebrew tap, MSI installer or package repository.

## Build from source

```bash
git clone https://github.com/VectoDE/ServerCommander.git
cd ServerCommander
go build -o build/server-commander ./src      # Linux/macOS
go build -o build\server-commander.exe ./src  # Windows
```

Run it:

```bash
./build/server-commander
```

The Go CI workflow builds for Linux and Windows, runs `go vet`, the tests
and `govulncheck` on every pull request.

## First start

After starting the binary you are in the interactive shell. Create a session
and connect:

```text
session add myserver
connect myserver
```

See [Configuration](CONFIGURATION.md) for the files ServerCommander creates
under the user config directory.

## Uninstall

1. Delete the binary.
2. Delete the configuration directory
   (`%AppData%\servercommander` on Windows,
   `~/.config/servercommander` on Linux,
   `~/Library/Application Support/servercommander` on macOS) if you also
   want to remove sessions and logs.

## Troubleshooting

- **`command not found`:** the binary is not in your `PATH` (`echo $PATH`,
  `$env:Path` in PowerShell).
- **`permission denied` (Linux/macOS):** `chmod +x server-commander`.
- **SSH/SFTP fails:** check that `ssh` and `sftp` are in `PATH`.
- **FTP connection fails:** the server must allow passive-mode connections;
  for FTPS enable `useTls` in the session.
- **Session file not readable:** check permissions of
  `sessions.json` (mode `0600`, owned by your user).

More help: [open an issue](https://github.com/VectoDE/ServerCommander/issues)
or read the [documentation](index.md).
