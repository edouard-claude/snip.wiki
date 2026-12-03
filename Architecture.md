# Architecture

## Design principles

- **Startup < 10ms** - snip intercepts every shell command; latency is critical
- **Graceful degradation** - if a filter fails, fall back to raw output
- **Exit code preservation** - always propagate the underlying tool's exit code
- **Lazy regex compilation** - `sync.Once` per pattern, reused across invocations
- **Zero CGO** - pure Go SQLite driver, static binaries, trivial cross-compilation
- **Goroutine concurrency** - stdout/stderr captured in parallel without thread pools
- **Minimal memory** - stream and filter line-by-line, don't buffer entire output

## Core loop

1. Intercept command via agent `PreToolUse` hook (or shell hook) - a command whose output feeds a pipe or a file redirection is left unfiltered, since a consumer depends on its exact count and content (see [[Integration]])
2. Route to matching filter via O(1) registry lookup
3. Execute original command, capture stdout/stderr via goroutines
4. Apply declarative filter pipeline (regex-based: keep/remove lines, reformat, template)
5. Output filtered result, track token savings in SQLite

## Project structure

```
cmd/snip/main.go        # Entry point
embed.go                # snip.EmbeddedFilters, re-exports filters.FS
filters/*.yaml          # 132 declarative filter definitions
filters/embed.go        # Embedded default filters (go:embed), stdlib-only package
pkg/                    # Public Go API, experimental (see Go Library)
  filter/               # Load filters, resolve the one for a command line
  engine/               # Apply a filter's pipeline to a string
internal/
  cli/                  # CLI routing, flag parsing (15 subcommands)
  config/               # TOML config loading (~/.config/snip/config.toml)
  display/              # Lipgloss terminal styling, gain report
  engine/               # Command execution (goroutines), pipeline orchestration
  filter/               # DSL types, 20 built-in actions, YAML parser, registry
  hook/                 # Agent PreToolUse hook handler (native Go, no bash/jq)
  hookaudit/            # Audit log of hook rewrite decisions (snip hook-audit)
  initcmd/              # Multi-agent hook installation (claude-code, cursor, codex, pi,
                        #   windsurf, cline, copilot, gemini, kilocode, antigravity, grok)
  discover/             # Session scanner for missed filter opportunities
  learn/                # Scan session history for failed commands, generate CLI-correction rules
  verify/               # Inline filter test runner
  trust/                # SHA-256 trust store for third-party filters
  economics/            # Model pricing tiers, $ savings estimates (snip cc-economics)
  inspect/              # Code quality checks on snip's own Go source
  pipeline/             # Pure pipeline application (no exec, config or tracking)
  resolve/              # Command line to filter resolution, shared by the CLI and pkg/filter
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

## Key modules

### Filter registry

Filters are loaded at startup from two sources:

1. **Embedded filters** - compiled into the binary via `go:embed` (132 filters)
2. **User filters** - loaded from `~/.config/snip/filters/`

User filters override embedded ones with the same name. The registry provides O(1) lookup by `command + subcommand`.

### Discover module (`internal/discover/`)

Scans Claude Code session JSONL files to identify commands that could benefit from snip filters. Reports which commands are already covered and which are missing filters. Supports `--all` (all projects) and `--since N` (last N days).

### Verify module (`internal/verify/`)

Runs inline test cases defined in filter YAML files. Each test provides an `input` and `expected` output. The verify runner applies the filter pipeline to the input and compares the result. Supports `--require-all` to enforce that every filter has at least one test.

### Trust module (`internal/trust/`)

SHA-256 trust store for third-party filter files. Filters in the global config directory (`~/.config/snip/`) are always trusted. Third-party filters from other directories can be explicitly trusted or untrusted. The trust store is persisted at `~/.config/snip/trusted.json`.

## Token estimation

Tokens are estimated using the `ceil(len(output) / 4)` heuristic - the same method used by rtk and most LLM token counters for English text. This avoids the overhead of loading a real tokenizer while staying within 5-10% accuracy.

## Why Go over Rust?

| | **rtk** (Rust) | **snip** (Go) |
|---|---|---|
| Filters | Compiled into the binary | Declarative YAML - no code needed |
| Concurrency | 2 OS threads | Goroutines |
| SQLite | Requires CGO + C compiler | Pure Go driver - static binary |
| Cross-compilation | Per-target C toolchain | `GOOS=linux GOARCH=arm64 go build` |
| Contributing a filter | Write Rust, wait for release | Write YAML, drop in a folder |
