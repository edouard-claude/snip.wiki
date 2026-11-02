# Filters

Filters are declarative YAML files. The binary is the engine, filters are data - the two evolve independently. Anyone can contribute a filter without knowing Go.

## Built-in filters

snip ships with **132 built-in filters** embedded in the binary, covering all major developer tools:

| Category | Count | Filters |
|----------|------:|---------|
| **Git** | 12 | status, log, diff, show, add, commit, push, pull, branch, fetch, stash, worktree |
| **GitHub CLI** | 3 | gh pr, gh issue, gh run |
| **Go** | 4 | go test, go build, go vet, golangci-lint |
| **Rust** | 7 | cargo test/build/check/clippy/install/nextest, rustc |
| **Python** | 11 | pytest, ruff, mypy, basedpyright, ty, pip, poetry, uv add/lock/remove/sync |
| **JavaScript/TypeScript** | 17 | jest, vitest, eslint, tsc, biome, oxlint, prettier, next, playwright, nx, turbo, npm, npx, yarn, pnpm install/list, prisma |
| **Ruby** | 6 | rspec, rubocop, rake, bundle, rails migrate, rails routes |
| **.NET** | 3 | dotnet build/test/format |
| **Elixir** | 2 | mix compile, mix format |
| **Docker/K8s** | 7 | docker build/ps/images/logs/compose, kubectl get/logs |
| **Cloud/Infra** | 6 | terraform, tofu, helm, ansible-playbook, gcloud, aws |
| **Build tools** | 14 | make, gcc, g++, gradle, gradlew, gradlew.bat, mvn, swift, xcodebuild, just, task, pio, trunk, mise |
| **Files/Search** | 7 | ls, find, grep, rg, diff, wc, tree |
| **Linting** | 6 | shellcheck, hadolint, markdownlint, markdownlint-cli2, yamllint, pre-commit |
| **Package managers** | 2 | brew, composer |
| **System/Network** | 14 | curl, wget, psql, jq, ping, ssh, rsync, df, du, ps, systemctl, iptables, stat, fail2ban |
| **Other** | 11 | jira, jj, yadm, gt, ollama, sops, skopeo, shopify, quarto, liquibase, spring-boot |

Run `snip discover` to see which of your commands already have filters.

Use `snip verify` to run inline tests across all filters and confirm they produce expected output.
`snip verify` runs the filters **embedded in the binary**, so rebuild it after editing anything in
`filters/`. `make verify` goes through `go run` and always sees the current sources.

### Savings by command

| Command | Before | After | Savings |
|---------|-------:|------:|--------:|
| `cargo test` | 591 tokens | 5 tokens | **99.2%** |
| `go test ./...` | 689 tokens | 16 tokens | **97.7%** |
| `git log` | 371 tokens | 53 tokens | **85.7%** |
| `git status` | 112 tokens | 16 tokens | **85.7%** |
| `git diff` | 355 tokens | 66 tokens | **81.4%** |
| `ls -laR` | 482 tokens | 242 tokens | **49.8%** |

## Custom filters

User filters live in `~/.config/snip/filters/` and take priority over built-in ones.

```bash
snip init                                    # creates the filters directory
vim ~/.config/snip/filters/my-tool.yaml      # create your filter
```

Filters loaded from anywhere **outside** `~/.config/snip/` (project-local `.snip/filters/`, a shared
checkout) are not loaded until you approve them by SHA-256:

```bash
snip trust .snip/filters                     # trust every YAML file in the directory
snip trust .snip/filters/my-tool.yaml        # or a single file
```

Untrusted files are skipped with a warning on stderr naming the `snip trust` command to run. The hash
covers the file content, so any edit invalidates the approval: re-run `snip trust` after each change.

### Worked example: a .NET filter

snip ships `dotnet-build`, `dotnet-test` and `dotnet-format`. Say your team also runs Entity Framework
migrations and `dotnet ef database update` floods the context with SQL and info logs. A custom filter:

```yaml
# ~/.config/snip/filters/dotnet-ef.yaml
name: "dotnet-ef"
version: 1
description: "Condensed dotnet ef: migrations applied and errors"

match:
  command: "dotnet"
  subcommand: "ef"

streams:
  - stdout
  - stderr

pipeline:
  - action: "strip_ansi"
  - action: "keep_lines"
    pattern: "(Applying migration|Reverting migration|Done\\.|No migrations|error|Error|Exception)"
  - action: "head"
    n: 40
    overflow_msg: "... more ef output"
  - action: "on_empty"
    message: "ok"

on_error: "passthrough"
```

Drop the file in place and run `dotnet ef database update` through snip: only the migration names and
any errors reach the LLM. No rebuild, no Go — the binary is the engine, filters are data.

Related knobs for .NET teams, in `config.toml` rather than YAML: raise `dotnet-test`'s line cap with
`[filters.override.dotnet-test] head = 500` when a big solution's failures get cut off, or exempt a
command entirely with `[filters.bypass] commands = ["dotnet publish"]`. See [[Configuration]].

## Filter anatomy

```yaml
name: "git-log"
version: 2
description: "Condense git log to hash + message"

match:
  command: "git"
  subcommand: "log"
  exclude_flags: ["--format", "--pretty", "--oneline", "-p", "--stat"]

inject:
  args: ["--pretty=format:%h %s (%ar) <%an>"]
  defaults:
    "-n": "10"

pipeline:
  - action: "keep_lines"
    pattern: "\\S"
  - action: "truncate_lines"
    max: 80
  - action: "format_template"
    template: "{{.count}} commits:\n{{.lines}}"

on_error: "passthrough"    # descriptive only, see below

tests:
  - name: "basic output"
    input: |
      abc1234 fix: something (2 hours ago) <dev>
    expected: |
      1 commits:
      abc1234 fix: something (2 hours ago) <dev>
```

### Sections

| Section | Required | Description |
|---------|----------|-------------|
| `name` | yes | Unique filter identifier |
| `version` | no | Filter version (for compatibility) |
| `description` | no | Human-readable description |
| `match` | yes | When this filter applies (only `match.command` is validated) |
| `inject` | no | Arguments to inject before execution |
| `streams` | no | Which streams to filter: `stdout`, `stderr` (default: `["stdout"]`) |
| `pipeline` | no | Ordered list of filter actions (each action name is validated) |
| `on_error` | no | Descriptive convention, not read by the engine (see below) |
| `tests` | no | Inline test cases (run with `snip verify`) |

Validation (`ValidateFilter`, `internal/filter/parser.go`) rejects a filter only for a missing `name`,
a missing `match.command`, an empty `match.subcommand` list, an unknown stream name, or a pipeline
entry with a missing or unknown action. `version` and the presence of `pipeline` are not checked.

### Error behavior

`on_error` is not configurable. The engine **always** falls back to the raw command output when a
filter fails, which is the graceful degradation design constraint. The `on_error: "passthrough"` key
present in the shipped filters is a descriptive convention: the field carries no YAML tag and is
never read by the pipeline. There is no `fail` mode.

### Match rules

- `command`: The base command (e.g., `git`, `go`)
- `subcommand`: The subcommand(s) to match. Accepts a scalar string (`subcommand: "log"`) or a list of exact subcommands (`subcommand: ["install", "add", "i"]`). If omitted, the filter matches every subcommand of the command. An empty string entry matches the bare command invocation, e.g. `subcommand: ["", "install"]` matches `yarn` and `yarn install` without matching `yarn why`
  Global options a command accepts before its subcommand are skipped for the match and kept at
  execution time: `git -C ../repo status`, `git --no-pager diff` and `git -c core.pager=cat log` reach
  the `git-status`, `git-diff` and `git-log` filters, with injected flags placed after the subcommand.
  The engine knows these options per command (currently `git`); an unknown leading flag fails closed
  and the command passes through unfiltered
- `exclude_flags`: Skip this filter if any of these flags are present. Matching is a **prefix** test
  (`strings.HasPrefix`), so `--stat` also excludes `--stat-count=30`
- `require_flags`: Only apply if all of these flags are present. Same prefix semantics as
  `exclude_flags`

### Inject rules

- `args`: Arguments to add to the command
- `defaults`: Default values for flags (only added if not already present). This is a YAML mapping,
  so Go iterates it in random order: the order in which several defaults are injected is not
  deterministic. Never write a filter whose output depends on it
- `skip_if_present`: Don't inject if any of these flags are already in the command. It is
  all-or-nothing: a single prefix match cancels the **entire** injection, `args` and `defaults`
  alike

See [[Filter DSL Reference]] for the complete action reference.

## Injected flags must not change the question

`inject.args` is for flags that reformat the answer, not for flags that suppress
part of it. `--pretty=format:...` reshapes what git prints and is fine.
`--stat` and `--no-merges` make git produce a different, smaller answer, and no
`overflow_msg` can mark content that was never generated.

Two rules follow, both applied to the bundled git filters in v0.23.1:

1. **A flag that suppresses content must be escapable.** Put the flag that asks
   for the full answer in `match.exclude_flags`, not in `inject.skip_if_present`.
   Skipping the injection is not enough: git emits both forms, and a later `head`
   cap can then eat the real payload. `git diff -p` now opts out of the filter
   entirely and returns the full patch.
2. **If the substitution stays, name it.** `git diff` answers with a diffstat and
   says so: `diffstat only, patch not produced. Full patch: git diff -p`.

`--no-merges` on `git log` failed both tests and was removed outright: it hid the
most recent commit on any PR-merge history and saved 0 tokens, since `-n` already
bounds the output.

## Counting stages and `{{.count}}`

`{{.count}}` in `format_template` is the number of lines reaching the template,
not the number of entities. It is only a valid count when every line at that
point is exactly one item.

It is wrong whenever an earlier stage emits a non-item line:

- a tool summary line (`git diff --stat` ends with `N files changed, ...`)
- an overflow marker from `head`, `tail` or `truncate_bytes`
- an `aggregate` summary

`head` makes it worse than off-by-one: past the cap the count is pinned at
`n + 1` regardless of the real total. Prefer letting the tool report its own
count (`--stat-count=30` keeps git's accurate summary inside the cap) over
recomputing one in the filter.

## `aggregate` replaces what it counts

Unless you set `append: true`, `aggregate` **discards the lines it counted** and
leaves only its summary. A filter whose template then reads `{{.lines}}` renders
that summary instead of the payload, so it prints a correct number and no
content, with nothing to say anything is missing.

Three shipped filters had this bug at once and it went unnoticed for months,
because the output looks deliberate:

```
$ snip run -- rails routes      # before
3 routes total (showing first 15):
routes: 3
```

`rails-routes` and `rails-migrate` were fixed with `append: true` plus a
`remove_lines` dropping the summary line the stage appends, since otherwise it
renders twice and occupies a slot in the cap.

`cargo-test` needed a different answer, and it is the more useful lesson: a
`remove_lines` placed after the stage that separates payload from noise will
happily delete payload. There, a panic message can contain a line reading
`... ok` or even a whole fake `test result:` summary. The fix was to drop the
per-test lines inside the state machine, on the far side of the `failures:`
boundary, so no later stage ever sees panic text at all.

**Rule of thumb:** every stage that drops or counts lines must sit where payload
and noise are still distinguishable. If it cannot, keep more output rather than
less: an extra line of noise costs a few tokens, a deleted stack trace costs the
agent a whole re-run.

