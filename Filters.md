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
version: 1
description: "Condense git log to hash + message"

match:
  command: "git"
  subcommand: "log"
  exclude_flags: ["--format", "--pretty", "--oneline"]

inject:
  args: ["--pretty=format:%h %s (%ar) <%an>", "--no-merges"]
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
