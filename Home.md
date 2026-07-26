# snip

**The extensible LLM token optimizer.** CLI proxy that filters shell output before it reaches your AI coding assistant's context window.

AI coding agents burn tokens on verbose shell output that adds zero signal. snip sits between your AI tool and the shell, filtering output through declarative YAML pipelines before it reaches the context window.

> **132 filters, 20 pipeline actions, 15 CLI commands, 6+ AI integrations.**

> Measured on a real Claude Code session: **128 commands, 2.3M tokens saved, 99.8% average savings.**

## Pages

- [[Installation]] - curl install, Homebrew, binary, from source
- [[Integration]] - Claude Code, Cursor, Codex, Windsurf, Cline, OpenCode, OpenClaw, standalone
- [[Gain Dashboard]] - Token savings reports and analytics
- [[Filters]] - 127 built-in filters, pipeline actions, custom filters
- [[Filter DSL Reference]] - Complete YAML schema and 19 action reference
- [[Configuration]] - TOML config, environment variables
- [[Architecture]] - Design decisions, internals, data flow
- [[Contributing]] - Development setup, adding filters, conventions

## Quick Start

```bash
# Quick install (macOS/Linux)
curl -fsSL https://raw.githubusercontent.com/edouard-claude/snip/master/install.sh | sh

# Or via Homebrew
brew install edouard-claude/tap/snip

# Or with Go
go install github.com/edouard-claude/snip/cmd/snip@latest
```

Then hook into your AI tool:

```bash
snip init                     # Claude Code (default)
snip init --agent cursor      # Cursor
snip init --agent codex       # OpenAI Codex
snip init --agent windsurf    # Windsurf
snip init --agent cline       # Cline / Roo Code
```

## Commands

| Command | Description |
|---------|-------------|
| `snip <command>` | Run command through filter pipeline |
| `snip init` | Install agent integration |
| `snip gain` | Show token savings dashboard |
| `snip discover` | Scan sessions for missed filter opportunities |
| `snip verify` | Run inline filter tests |
| `snip config` | Show current configuration |
| `snip proxy` | Passthrough without filtering (optional `--` separator) |
| `snip hook` | Handle agent PreToolUse/shell hook |

## How It Works

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────┐     ┌────────────┐
│ Claude Code │────>│ snip intercept  │────>│ run command  │────>│   filter   │
│  runs git   │     │  match filter   │     │  capture I/O │     │  pipeline  │
└─────────────┘     └─────────────────┘     └──────────────┘     └─────┬──────┘
                                                                       │
                    ┌─────────────────┐     ┌──────────────┐           │
                    │   Claude Code   │<────│ track savings│<──────────┘
                    │  sees filtered  │     │  in SQLite   │
                    └─────────────────┘     └──────────────┘
```
