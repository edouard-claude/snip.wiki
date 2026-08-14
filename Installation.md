# Installation

## Quick install (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/edouard-claude/snip/master/install.sh | sh
```

This auto-detects your OS and architecture, downloads the latest release, and installs to `/usr/local/bin`. If that directory is missing or not writable, the installer falls back to `~/.local/bin` (make sure it is on your `PATH`).

## Homebrew

```bash
brew install edouard-claude/tap/snip
```

> Homebrew core submission is pending. For now, use the tap above.

Updates:

```bash
brew upgrade snip
```

## From GitHub Releases

Download the latest binary for your platform from [Releases](https://github.com/edouard-claude/snip/releases).

### macOS (Apple Silicon)

```bash
curl -Lo snip.tar.gz https://github.com/edouard-claude/snip/releases/latest/download/snip_$(curl -s https://api.github.com/repos/edouard-claude/snip/releases/latest | grep tag_name | cut -d'"' -f4 | tr -d v)_darwin_arm64.tar.gz
tar xzf snip.tar.gz && mv snip /usr/local/bin/
```

### macOS (Intel)

```bash
curl -Lo snip.tar.gz https://github.com/edouard-claude/snip/releases/latest/download/snip_$(curl -s https://api.github.com/repos/edouard-claude/snip/releases/latest | grep tag_name | cut -d'"' -f4 | tr -d v)_darwin_amd64.tar.gz
tar xzf snip.tar.gz && mv snip /usr/local/bin/
```

### Linux (x86_64)

```bash
curl -Lo snip.tar.gz https://github.com/edouard-claude/snip/releases/latest/download/snip_$(curl -s https://api.github.com/repos/edouard-claude/snip/releases/latest | grep tag_name | cut -d'"' -f4 | tr -d v)_linux_amd64.tar.gz
tar xzf snip.tar.gz && sudo mv snip /usr/local/bin/
```

### Linux (ARM64)

```bash
curl -Lo snip.tar.gz https://github.com/edouard-claude/snip/releases/latest/download/snip_$(curl -s https://api.github.com/repos/edouard-claude/snip/releases/latest | grep tag_name | cut -d'"' -f4 | tr -d v)_linux_arm64.tar.gz
tar xzf snip.tar.gz && sudo mv snip /usr/local/bin/
```

### Windows (x86_64)

1. Download the latest `.zip` from [Releases](https://github.com/edouard-claude/snip/releases) - look for `snip_*_windows_amd64.zip`
2. Extract `snip.exe` from the archive
3. Move it to a directory in your `PATH` (e.g., `C:\Users\<you>\bin\`)

Or via PowerShell:

```powershell
$version = (Invoke-RestMethod "https://api.github.com/repos/edouard-claude/snip/releases/latest").tag_name -replace 'v',''
Invoke-WebRequest "https://github.com/edouard-claude/snip/releases/latest/download/snip_${version}_windows_amd64.zip" -OutFile snip.zip
Expand-Archive snip.zip -DestinationPath .
Move-Item snip.exe "$env:USERPROFILE\bin\snip.exe"
```

### Windows (ARM64)

Same steps as above, using `snip_*_windows_arm64.zip` instead.

## With Go

```bash
go install github.com/edouard-claude/snip/cmd/snip@latest
```

This works on any platform with Go 1.25+ installed. The binary is placed in `$GOPATH/bin` (or `$HOME/go/bin`).

## From source

```bash
git clone https://github.com/edouard-claude/snip.git
cd snip && make install
```

`make install` builds the binary and copies it to the destination resolved by `scripts/install-path`, in this
order: `$GOBIN`, then `go env GOBIN`, then the first entry of `GOPATH` plus `/bin`. Set `GOBIN` to pick a
different directory.

To replace an already installed snip in place, use `make upgrade` instead: it resolves the destination from the
`snip` currently on your `PATH` (symlinks followed), falling back to the same order as above. `GOBIN` still wins
when set.

```bash
make upgrade        # replace the active snip
make upgrade-lite   # replace it with the lite variant
```

**Requirements:** Go 1.25.8+

## Lite build

The default build embeds `modernc.org/sqlite` for token tracking. The lite variant drops it:

```bash
make build-lite     # local binary, built with -tags lite
make install-lite   # same, installed through scripts/install-path
```

The lite binary is roughly 5 MB smaller and starts about 3 ms faster, because the SQLite driver's `init()` is
no longer linked in. Everything on the filtering path behaves identically.

What it costs you: `snip gain` and `snip cc-economics` need the tracking database and are unavailable. They do
not fail silently - both print an explicit error:

```
gain requires full build (this binary was built with -tags lite)
```

GoReleaser publishes **only the full variant**, so the released binaries, the install script, and the Homebrew
cask all give you tracking. Lite is a build-it-yourself option.

## Verify installation

```bash
snip --version
```
