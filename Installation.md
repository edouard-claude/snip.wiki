# Installation

## Homebrew (recommended)

```bash
brew install edouard-claude/tap/snip
```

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

## From source

```bash
go install github.com/edouard-claude/snip/cmd/snip@latest
```

Or build locally:

```bash
git clone https://github.com/edouard-claude/snip.git
cd snip && make install
```

**Requirements:** Go 1.24+

## Verify installation

```bash
snip --version
```
