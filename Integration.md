# Integration

## Claude Code

```bash
snip init
```

This installs a `PreToolUse` hook that transparently rewrites supported commands. Claude Code never sees the substitution — it receives compressed output as if the original command produced it.

**Supported commands:** `git`, `go`, `cargo`, `npm`, `npx`, `yarn`, `pnpm`, `docker`, `kubectl`, `make`, `pip`, `pytest`, `jest`, `tsc`, `eslint`, `rustc`.

To remove:

```bash
snip init --uninstall
```

## Cursor

Cursor supports hooks since v1.7 via `~/.cursor/hooks.json`:

```json
{
  "version": 1,
  "hooks": {
    "beforeShellExecution": [
      { "command": "snip hook" }
    ]
  }
}
```

## Aider / Windsurf / Other Tools

Use shell aliases:

```bash
# Add to ~/.bashrc or ~/.zshrc
alias git="snip git"
alias go="snip go"
alias cargo="snip cargo"
```

Or instruct the LLM via system prompt to prefix commands with `snip`.

## Standalone

snip works without any AI tool:

```bash
snip git log -10
snip go test ./...
snip gain
```

## How the hook works

When `snip init` runs, it registers `snip hook` as a `PreToolUse` hook in Claude Code's `settings.json`. No bash script, no `jq` dependency -- everything is handled natively in Go.

The hook intercepts every `Bash` tool call and:

1. Reads the JSON payload from stdin
2. Extracts the command from Claude's tool input
3. Checks if the base command has a matching filter in the YAML registry
4. If yes: rewrites the command to route through `snip`
5. If no: produces no output (command passes through unchanged)

The replacement is transparent to Claude Code -- it sees the filtered output as if the original command produced it. Exit codes are always preserved. On any error, the hook exits 0 (graceful degradation).
