# Architecture

## Design principles

- **Startup < 10ms** — snip intercepts every shell command; latency is critical
- **Graceful degradation** — if a filter fails, fall back to raw output
- **Exit code preservation** — always propagate the underlying tool's exit code
- **Lazy regex compilation** — `sync.Once` per pattern, reused across invocations
- **Zero CGO** — pure Go SQLite driver, static binaries, trivial cross-compilation
- **Goroutine concurrency** — stdout/stderr captured in parallel without thread pools
- **Minimal memory** — stream and filter line-by-line, don't buffer entire output

## Core loop

1. Intercept command via Claude Code `PreToolUse` hook
2. Route to matching filter via O(1) registry lookup
3. Execute original command, capture stdout/stderr via goroutines
4. Apply declarative filter pipeline (regex-based: keep/remove lines, reformat, template)
5. Output filtered result, track token savings in SQLite

## Project structure

```
cmd/snip/main.go        # Entry point
embed.go                # Embedded default filters (go:embed)
filters/*.yaml          # Declarative filter definitions
internal/
  cli/                  # CLI routing, flag parsing
  config/               # TOML config loading
  display/              # Lipgloss terminal styling, gain report
  engine/               # Command execution (goroutines), pipeline orchestration
  filter/               # DSL types, 16 built-in actions, YAML parser, registry
  initcmd/              # Claude Code hook installation
  tracking/             # SQLite token tracking (pure Go, no CGO)
  tee/                  # Raw output recovery on failure
  utils/                # Truncate, StripANSI, EstimateTokens, LazyRegex
```

## Data flow

```
                         ┌─────────────────────────────────────┐
                         │            engine/pipeline.go       │
                         │                                     │
  args ──> cli/cli.go ──>│  1. Registry.Match(command)         │
                         │  2. exec.Command() + goroutines     │
                         │  3. filter.Apply(pipeline, output)  │
                         │  4. tracker.Track(stats)            │
                         │  5. display.PrintFiltered(result)   │
                         │                                     │
                         └─────────────────────────────────────┘
```

## Filter registry

Filters are loaded at startup from two sources:

1. **Embedded filters** — compiled into the binary via `go:embed`
2. **User filters** — loaded from `~/.config/snip/filters/`

User filters override embedded ones with the same name. The registry provides O(1) lookup by `command + subcommand`.

## Token estimation

Tokens are estimated using the `ceil(len(output) / 4)` heuristic — the same method used by rtk and most LLM token counters for English text. This avoids the overhead of loading a real tokenizer while staying within 5-10% accuracy.

## Why Go over Rust?

| | **rtk** (Rust) | **snip** (Go) |
|---|---|---|
| Filters | Compiled into the binary | Declarative YAML — no code needed |
| Concurrency | 2 OS threads | Goroutines |
| SQLite | Requires CGO + C compiler | Pure Go driver — static binary |
| Cross-compilation | Per-target C toolchain | `GOOS=linux GOARCH=arm64 go build` |
| Contributing a filter | Write Rust, wait for release | Write YAML, drop in a folder |
