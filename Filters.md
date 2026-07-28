# Filters

Filters are declarative YAML files. The binary is the engine, filters are data - the two evolve independently. Anyone can contribute a filter without knowing Go.

## Built-in filters

snip ships with **127 built-in filters** embedded in the binary, covering all major developer tools:

| Category | Count | Filters |
|----------|------:|---------|
| **Git** | 12 | status, log, diff, show, add, commit, push, pull, branch, fetch, stash, worktree |
| **GitHub CLI** | 3 | gh pr, gh issue, gh run |
| **Go** | 4 | go test, go build, go vet, golangci-lint |
| **Rust** | 7 | cargo test/build/check/clippy/install/nextest, rustc |
| **Python** | 8 | pytest, ruff, mypy, basedpyright, ty, pip, poetry, uv |
| **JavaScript/TypeScript** | 17 | jest, vitest, eslint, tsc, biome, oxlint, prettier, next, playwright, nx, turbo, npm, npx, yarn, pnpm, prisma |
| **Ruby** | 6 | rspec, rubocop, rake, bundle, rails migrate, rails routes |
| **.NET** | 3 | dotnet build/test/format |
| **Docker/K8s** | 7 | docker build/ps/images/logs/compose, kubectl get/logs |
| **Cloud/Infra** | 6 | terraform, tofu, helm, ansible-playbook, gcloud, aws |
| **Build tools** | 13 | make, gcc, g++, gradle, gradlew, mvn, swift, xcodebuild, just, task, pio, trunk, mise |
| **Files/Search** | 7 | ls, find, grep, rg, diff, wc, tree |
| **Linting** | 5 | shellcheck, hadolint, markdownlint, yamllint, pre-commit |
| **Package managers** | 4 | brew, composer, poetry, uv |
| **System/Network** | 14 | curl, wget, psql, jq, ping, ssh, rsync, df, du, ps, systemctl, iptables, stat, fail2ban |
| **Other** | 11 | jira, jj, yadm, gt, ollama, sops, skopeo, shopify, quarto, liquibase, spring-boot |

Run `snip discover` to see which of your commands already have filters.

Use `snip verify` to run inline tests across all filters and confirm they produce expected output.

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

on_error: "passthrough"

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
| `version` | yes | Filter version (for compatibility) |
| `description` | no | Human-readable description |
| `match` | yes | When this filter applies |
| `inject` | no | Arguments to inject before execution |
| `streams` | no | Which streams to filter: `stdout`, `stderr` (default: `["stdout"]`) |
| `pipeline` | yes | Ordered list of filter actions |
| `on_error` | no | Error behavior: `passthrough` (default) or `fail` |
| `tests` | no | Inline test cases (run with `snip verify`) |

### Match rules

- `command`: The base command (e.g., `git`, `go`)
- `subcommand`: The subcommand(s) to match. Accepts a scalar string (`subcommand: "log"`) or a list of exact subcommands (`subcommand: ["install", "add", "i"]`). If omitted, the filter matches every subcommand of the command. An empty string entry matches the bare command invocation, e.g. `subcommand: ["", "install"]` matches `yarn` and `yarn install` without matching `yarn why`
- `exclude_flags`: Skip this filter if any of these flags are present
- `require_flags`: Only apply if all of these flags are present

### Inject rules

- `args`: Arguments to add to the command
- `defaults`: Default values for flags (only added if not already present)
- `skip_if_present`: Don't inject if any of these flags are already in the command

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

