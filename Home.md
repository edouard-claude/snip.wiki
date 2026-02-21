# snip

**CLI proxy that cuts LLM token waste from shell output.**

AI coding agents burn tokens on verbose shell output that adds zero signal. snip sits between your AI tool and the shell, filtering output through declarative YAML pipelines before it reaches the context window.

> Measured on a real Claude Code session: **128 commands, 2.3M tokens saved, 99.8% average savings.**

## Pages

- [[Installation]] — Homebrew, binary, from source
- [[Integration]] — Claude Code, Cursor, Aider, standalone
- [[Gain Dashboard]] — Token savings reports and analytics
- [[Filters]] — Built-in filters, pipeline actions, custom filters
- [[Filter DSL Reference]] — Complete YAML schema and action reference
- [[Configuration]] — TOML config, environment variables
- [[Architecture]] — Design decisions, internals, data flow
- [[Contributing]] — Development setup, adding filters, conventions

## Quick Start

```bash
brew install edouard-claude/tap/snip
snip init
# Done. Every shell command Claude runs now goes through snip.
```

## How It Works

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────┐     ┌────────────┐
│ Claude Code │────> │ snip intercept  │────>│ run command  │────>│   filter   │
│ runs `git`  │     │ match filter    │     │ capture I/O  │     │  pipeline  │
└─────────────┘     └─────────────────┘     └──────────────┘     └─────┬──────┘
                                                                       │
                    ┌─────────────────┐     ┌──────────────┐           │
                    │  Claude Code    │<────│ track savings│<──────────┘
                    │  sees filtered  │     │ in SQLite    │
                    └─────────────────┘     └──────────────┘
```
