# Integration

snip integrates with every major AI coding assistant. One binary, universal compatibility.

| Tool | Install | Method |
|------|---------|--------|
| **Claude Code** | `snip init` | PreToolUse hook (native) |
| **Cursor** | `snip init --agent cursor` | beforeShellExecution hook (native) |
| **Grok Build (xAI)** | `snip init --agent grok` | PreToolUse hook (deny + re-run suggestion) |
| **Codex (OpenAI)** | `snip init --agent codex` | PreToolUse hook (native) |
| **Windsurf** | `snip init --agent windsurf` | .windsurfrules prompt injection |
| **Cline / Roo Code** | `snip init --agent cline` | .clinerules prompt injection |
| **Pi** | `snip init --agent pi` | PreToolUse hook (via `@hsingjui/pi-hooks`) |
| **OpenCode** | [opencode-snip](https://github.com/VincentHardouin/opencode-snip) plugin | tool.execute.before hook |
| **OpenClaw** | `openclaw plugins install openclaw-snip` | plugin |
| **GitHub Copilot CLI / VS Code** | `snip init --agent copilot` | preToolUse hook (native) |
| **Gemini** | `snip init --agent gemini` | GEMINI.md prompt injection |
| **Kilo Code** | `snip init --agent kilocode` | .kilocode/rules/snip-rules.md prompt injection |
| **Antigravity** | `snip init --agent antigravity` | .agents/rules/snip-rules.md prompt injection |
| **Aider / anything else** | shell aliases | prefix commands with snip |

## Claude Code

```bash
snip init
```

This installs a `PreToolUse` hook that transparently rewrites supported commands. Claude Code never sees the substitution - it receives compressed output as if the original command produced it.

**Supported commands:** 132 filters covering git, go, cargo, npm, yarn, pnpm, docker, kubectl, terraform, aws, gh, and 80+ more tools.

The hook is written to `settings.json` under Claude Code's own config directory: `CLAUDE_CONFIG_DIR` when set,
`~/.claude` otherwise. The same variable is honored when snip reads session history (`snip discover`,
`snip learn`), so a relocated Claude Code config needs no extra flag.

Commands containing a command substitution (`$(...)` or backticks), a process substitution (`<(...)`, `>(...)`)
or a carriage return are passed through untouched, with no rewrite at all. snip cannot inspect what the shell
substitutes at run time, so wrapping such a command would attest something it never saw - and would suppress
Claude Code's confirmation prompt for it. Correctness over savings (issue #88).

To remove:

```bash
snip init --uninstall
```

## Cursor

```bash
snip init --agent cursor
```

This patches `~/.cursor/hooks.json` with a `beforeShellExecution` hook. Works the same way as Claude Code.

To remove:

```bash
snip init --agent cursor --uninstall
```

## Grok Build (xAI)

```bash
snip init --agent grok
```

This writes `~/.grok/hooks/snip.json` with a `PreToolUse` hook whose matcher covers Grok Build's shell tool (`run_terminal_cmd`, and the `Bash` alias it also accepts).

Unlike Claude Code, Grok Build's hook contract is **allow/deny only** - there is no `updatedInput` equivalent, so a hook cannot rewrite a command in place. snip therefore uses a deny-and-steer pattern: a matched command is denied with a reason telling the agent to re-run it through snip. Codex used to work this way too, but now rewrites natively (see below).

```
{"decision":"deny","reason":"snip can filter this command. Re-run as: \"/usr/local/bin/snip\" run -- git log -10"}
```

The deny only takes effect when the hook exits with code 2; snip exits 0 on every other path. Commands with no matching filter, and commands already wrapped in snip, pass through untouched. Grok Build hooks are fail-open: a crash, timeout, or malformed output lets the command run unfiltered, so a broken snip never blocks the agent.

Grok Build also speaks a different payload dialect: its PreToolUse JSON uses camelCase keys (`toolName`,
`toolInput`) where Claude Code uses snake_case (`tool_name`, `tool_input`). `snip hook grok` is a separate
handler for exactly that reason - pointing Grok at the plain `snip hook` would silently match nothing.

Verify the hook is loaded with `grok inspect` or `/hooks-list`.

### Prompt-injection mode

Grok Build reads `AGENTS.md` natively, so prompt injection is available as an alternative:

```bash
snip init --agent grok --mode prompt   # creates AGENTS.md
```

`AGENTS.md` is shared with the Codex integration. Because both agents write byte-identical content, snip cannot tell which one created the file and **never deletes it on uninstall** - it prints a reminder to remove it manually if unused.

To remove:

```bash
snip init --agent grok --uninstall
```

## Codex

```bash
snip init --agent codex
```

This patches `~/.codex/hooks.json` with a native `PreToolUse` hook. Supported commands are rewritten
transparently through snip, so the model runs commands normally and sees only the filtered output.

Codex hooks are **enabled by default**, so `snip init` writes no feature flag. It only reacts to what is
already in `~/.codex/config.toml`:

- `[features].codex_hooks` is the deprecated spelling. If it is set to `true`, snip renames the key in place to
  `hooks` (or comments it out when a canonical `hooks` entry already exists), preserving your comments, quoting
  and key order, and backing the file up as `config.toml.bak`.
- If either key is explicitly `false`, snip **refuses to install** rather than silently overriding your choice:
  set it to `true` (or remove the line) and re-run `snip init --agent codex`.

**Codex CLI 0.131.0 or later is required** for `PreToolUse` `updatedInput`. On an older release the hook cannot
rewrite anything, and you want the prompt-injection mode below instead.

Codex accepts a rewrite only as `updatedInput` together with `permissionDecision: "allow"`; neither is
accepted without the other. That `allow` is a syntactic requirement for the rewrite to be read, **not** an
approval grant: Codex's PreToolUse result is continue-or-block only, and the rewritten command still goes
through Codex's normal sandbox and approval assessment. Real approval decisions live in the separate
`PermissionRequest` hook.

Because of that contract, snip rewrites only when **every** runnable segment is a command it recognises.
Mixed commands, pipelines with an uninspected tail, and anything containing a command substitution or
process substitution pass through untouched, so an unknown segment can never ride along on a rewrite.

Use `snip proxy -- <command>` when full unfiltered output is required.

For older Codex releases without `PreToolUse` input rewriting, the legacy project-scoped prompt
integration still works:

```bash
snip init --agent codex --mode prompt   # creates AGENTS.md
```

To remove:

```bash
snip init --agent codex --uninstall
```

## Pi

```bash
snip init --agent pi
```

This patches `~/.pi/agent/settings.json` with a `PreToolUse` entry matching Pi's shell tool, which it names
`bash` (lowercase) where Claude Code uses `Bash`.

Pi itself only exposes hooks through a TypeScript event system, so the Claude Code-compatible JSON snip writes
is interpreted at runtime by a community extension. Install it once:

```bash
pi install npm:@hsingjui/pi-hooks
```

then run `/reload` (or restart Pi) so the hook config takes effect.

To remove:

```bash
snip init --agent pi --uninstall
```

## Windsurf / Cline / Gemini / Kilo Code / Antigravity

```bash
snip init --agent windsurf      # creates .windsurfrules
snip init --agent cline         # creates .clinerules
snip init --agent gemini        # creates GEMINI.md
snip init --agent kilocode      # creates .kilocode/rules/snip-rules.md
snip init --agent antigravity   # creates .agents/rules/snip-rules.md
```

These agents use prompt injection: a markdown file instructs the LLM to prefix shell commands with snip. Project-scoped (created in the current directory), and parent directories are created as needed.

To remove:

```bash
snip init --agent windsurf --uninstall
snip init --agent cline --uninstall
snip init --agent gemini --uninstall
snip init --agent kilocode --uninstall
snip init --agent antigravity --uninstall
```

Uninstalling also removes the parent directories it created, when they end up empty.

## GitHub Copilot CLI / VS Code

```bash
snip init --agent copilot
```

This writes `~/.copilot/hooks/snip.json`, a `preToolUse` command hook that pipes every command through `snip hook copilot`. GitHub Copilot CLI hooks are GA. The hook is **fail-closed** (a non-zero exit denies the command), so keep the snip binary at the installed path - snip itself always exits 0 and never blocks a command.

`snip hook copilot` accepts both host shapes and replies with the envelope each expects:

- **GitHub Copilot CLI** (`toolArgs`): a flat response whose rewrite lives in `modifiedArgs`.
- **VS Code agent hooks** (`tool_input`, Claude-style): the `hookSpecificOutput` envelope whose rewrite lives in `updatedInput`.

As with Claude Code, snip auto-allows a rewritten command only when every segment is a snip-supported command; otherwise it rewrites for token savings but leaves the decision to the host, so you are still prompted for any uninspected segment.

For the older prompt-injection setup (writes `.github/copilot-instructions.md`):

```bash
snip init --agent copilot --mode prompt
```

VS Code's agent hooks are still in Preview, so snip does not auto-write a VS Code config; wire `snip hook copilot` manually as a `PreToolUse` command hook (e.g. under `.github/hooks/` or via the `chat.hookFilesLocations` setting) - the handler already understands VS Code's payload.

To remove (clears both the hook file and a legacy prompt file):

```bash
snip init --agent copilot --uninstall
```

## OpenCode

Install the [opencode-snip](https://github.com/VincentHardouin/opencode-snip) plugin by adding it to your OpenCode config (`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["opencode-snip@latest"]
}
```

The plugin uses the `tool.execute.before` hook to automatically prefix all commands with `snip`.

> **Agent shells do not read your profile.** OpenCode (CLI and desktop) runs its bash tool in a non-login, non-interactive shell, so `PATH` additions from `~/.zshrc` or `~/.profile` (typically `~/.local/bin`) are missing and a plugin probing for a bare `snip` finds nothing. Point the plugin at the absolute path instead (`command -v snip` in your terminal prints it), or install snip in a directory already on the system `PATH` such as `/usr/local/bin`. The same applies to any agent, sandbox or CI job that discovers snip through `PATH`.

## OpenClaw

```bash
openclaw plugins install openclaw-snip
```

## Aider and everything else

For an agent snip has no dedicated integration for, use shell aliases to route commands through snip:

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

### Transparent runner prefixes

When you run a wrapped command directly, snip detects transparent runner prefixes and filters the **inner** command:

```bash
snip uv run pytest      # applies the pytest filter, runs the full `uv run pytest`
snip poetry run mypy .  # applies the mypy filter
```

Built-in prefixes: `uv run`, `poetry run`, `pdm run`, `pipenv run`, `rye run`, `hatch run`, plus the shell
built-ins `noglob`, `nocorrect`, `command` and `exec` (and any you configure). snip locates the inner command
(e.g. `pytest`), applies its filter, and still executes the complete wrapper. Savings are recorded in
`snip gain`.

The two groups differ in how tolerant they are of flags. Package runners accept their own options before the
inner command (`uv run --python 3.12 pytest` still filters `pytest`). The shell built-ins do not: the inner
command must follow the prefix directly, because their flags change what the line does - `command -v pytest`
is a lookup that never executes pytest, so filtering it would be wrong.

Remote-code runners (`npx`, `bunx`, `pnpm dlx`) are deliberately excluded: they fetch and execute arbitrary
code and must not be treated as transparent pass-throughs.

The inner command's filter takes precedence over any filter of the runner itself: with
`transparent_prefixes = ["npx"]`, `npx vitest run` gets the vitest filter even though the built-in npx filter
matches too (and even when that npx filter is disabled). It fails closed: if the inner command is unknown, or
its filter is excluded by flags, the runner's own filter applies when it has one, otherwise the command passes
through unfiltered. A disabled inner filter passes the command through, the same as running the inner command
directly.

### npm scripts

`npm test` and `npm run <script>` are resolved through `package.json`: snip reads the script, and when it is a
single plain command whose tool has a filter, that filter applies to the output.

```bash
snip npm test              # "test": "vitest run"        -> vitest filter
snip npm run typecheck     # "typecheck": "tsc --noEmit"  -> tsc filter
snip npm test -- --coverage   # arguments after -- count as the tool's own
```

The script runs exactly as typed: snip cannot inject into a command line that lives in `package.json`, so a
filter whose pipeline expects its injected flags (`git-status`, `pytest`) is skipped and the script passes
through. An env assignment prefix (`NODE_ENV=test vitest`) and a path-qualified tool
(`node_modules/.bin/vitest`) are fine. It also fails closed, and the command passes through unfiltered, when
the script chains several commands (`eslint . && prettier --check .`, since one filter would mangle the other
tool's lines), uses command substitution, runs a tool snip has no filter for, or when an npm option surrounds
the script name (`--workspace`, `--prefix`, `--silent`). Only `npm` is resolved this way for now.

## How the hook works

When `snip init` runs, it registers `snip hook` as a `PreToolUse` hook in Claude Code's `settings.json` (or the equivalent for other agents). No bash script, no `jq` dependency - everything is handled natively in Go.

The hook intercepts every `Bash` tool call and:

1. Reads the JSON payload from stdin
2. Extracts the command from the agent's tool input
3. Checks if the base command has a matching filter in the YAML registry
4. If yes: rewrites the command to route through `snip` (unless its output feeds a pipe or a file redirection - see below)
5. If no: produces no output (command passes through unchanged)

The replacement is transparent to the agent - it sees the filtered output as if the original command produced it. Exit codes are always preserved. On any error, the hook exits 0 (graceful degradation).

### Diagnosing hook decisions

Because a hook that does nothing looks exactly like a hook that is not installed, snip can log what it decided
and why. Logging is off by default; set `SNIP_HOOK_AUDIT=1` in the agent's environment to turn it on, then
read the log back:

```bash
snip hook-audit             # last 20 events
snip hook-audit --tail 50   # last 50
snip hook-audit --clear     # wipe the log
```

```
snip hook-audit - recent hook activity

Time                 Command                  Base     Matched   Rewritten
2026-06-26 14:02     git log -10              git      yes       yes
2026-06-26 14:03     tar xzf build.tgz        tar      no        no
```

Each row tells you the base command snip extracted, whether a filter matched it, and whether the command was
actually rewritten - which is what separates "no filter for this tool" from "matched but left raw on purpose"
(a pipe, a redirection, a shell block). The log lives at `~/.local/share/snip/hook-audit.log` as JSONL, capped
at 1000 lines, and writing to it is best-effort: a failure there never affects the command.

### Piped and redirected commands

The hook splits a command on top-level `;`, `&&`, `||`, `&` and newlines, then rewrites each resulting group whose base command snip supports.

Within a group, a command is wrapped **only when its output is read directly by the agent**. A command whose stdout feeds a downstream consumer is deliberately left raw:

| Command | Behavior |
|---|---|
| `grep -rn foo .` | Filtered (the agent reads the output) |
| `grep -rn foo . \| wc -l` | **Left raw** (a pipe stage consumes it) |
| `grep -rn foo . > out.txt` | **Left raw** (redirected to a file) |
| `grep -rn foo . \| wc -l && go test ./...` | `grep` left raw, `go test` filtered |

The reason is correctness. snip's filters are lossy by design: they compact paths, truncate lines, cap matches and reformat output. That is safe when an agent reads the result, but a pipe stage or a file redirection depends on the producer's exact count and content. Filtering there would silently corrupt it - `grep ... | wc -l` would report the capped count instead of the real one, and `> out.txt` would persist snip's compacted view instead of the real output.

Redirection detection is fail-safe: any unquoted top-level `>` counts (`>`, `>>`, `2>`, `&>`). Over-detecting only forgoes compaction, whereas a miss would corrupt a file.

This costs very little in practice: only the final stage of a pipeline reaches the agent, and snip never filtered that stage anyway.

Auto-allow is unaffected. A raw redirected producer does not block auto-allow of a wrapped sibling group (`git log > out.txt && go test ./...` is still auto-allowed, with `go test` filtered), while an uninspected pipe tail still leaves the decision to the host.

### Shell blocks and heredocs

That per-group rule is not enough on its own, because the segmenter's boundaries are not the shell's. A loop
body is a group like any other, but `done | wc -l` sits in a *different* group from the body, so the consumer
check above never saw it. The body was wrapped and the pipe read snip's compacted view (issue #133).

snip therefore tracks which compound command it is inside, and **nothing inside a block it detects is ever
rewritten**:

| Command | Behavior |
|---|---|
| `for f in *.go; do go vet $f; done` | Body left raw |
| `if go build ./...; then go test ./...; fi` | Bodies left raw |
| `f() { go test ./...; }` and `function f { ... }` | Body left raw |
| `(cd sub && go test ./...)` | Body left raw |
| `for ... done \| wc -l` then `go test ./...` | Body raw, `go test` still filtered |

Openers are the reserved words `if`, `while`, `until`, `for`, `select` and `case`, a `{` standing alone in
command position, and a `(` in command position. Reserved words count only in command position and comments
are skipped, so `echo done` and `# done` close nothing. The scope is per-block, not per-message: a loop does
not disable filtering for unrelated commands beside it.

Heredoc bodies are copied through untouched. Previously they were segmented like commands, so
`cat <<EOF` / `go test ./...` / `EOF` had `snip run --` injected into the text being written to disk.

The trade is deliberate and matches the redirection rule above: a *missed* opener costs correctness, so
openers are matched on the shell's own rule; a *spurious* or unmatched one costs only savings, and the
remainder of that command is passed through raw. snip does not try to work out whether a block's output has
a consumer and rewrite the body when it does not, because resolving that fails towards wrong output.
