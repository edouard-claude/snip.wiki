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
      { "command": "~/.claude/hooks/snip-rewrite.sh" }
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

When `snip init` runs, it creates a hook script at `~/.claude/hooks/snip-rewrite.sh` and registers it as a `PreToolUse` hook in Claude Code's settings.

The hook intercepts every `Bash` tool call and:

1. Extracts the command from Claude's tool input
2. Checks if snip has a matching filter
3. If yes: replaces the command with `snip <command>`
4. If no: passes the command through unchanged

The replacement is transparent to Claude Code — it sees the filtered output as if the original command produced it. Exit codes are always preserved.
