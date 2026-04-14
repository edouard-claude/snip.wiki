# Filters

Filters are declarative YAML files. The binary is the engine, filters are data — the two evolve independently. Anyone can contribute a filter without knowing Go.

## Built-in filters

snip ships with 22 built-in filters embedded in the binary:

| Filter | Command | What it does |
|--------|---------|-------------|
| `git-status` | `git status` | Categorized status with file counts |
| `git-diff` | `git diff` | Stat summary, truncated to 30 files |
| `git-log` | `git log` | One-line per commit: hash + message + author + date |
| `go-test` | `go test` | Pass/fail summary with failure details |
| `cargo-test` | `cargo test` | Pass/fail summary with failure details |
| `rspec` | `rspec` | Pass/fail summary for Ruby RSpec |
| `rails-routes` | `rails routes` | Filtered Rails routes output |
| `rails-migrate` | `rails db:migrate` | Filtered Rails migration output |
| `bundle-install` | `bundle install` | Filtered Bundler output |
| `npm-install` | `npm` | Basic npm output filtering |
| `npx` | `npx` | Basic npx output filtering |
| `yarn-install` | `yarn` | Basic yarn output filtering |
| `pnpm-install` | `pnpm` | Basic pnpm output filtering |
| `docker-build` | `docker` | Basic docker output filtering |
| `kubectl-get` | `kubectl` | Basic kubectl output filtering |
| `make` | `make` | Basic make output filtering |
| `pip-install` | `pip` | Basic pip output filtering |
| `pytest` | `pytest` | Basic pytest output filtering |
| `jest` | `jest` | Basic jest output filtering |
| `tsc` | `tsc` | Basic tsc output filtering |
| `eslint` | `eslint` | Basic eslint output filtering |
| `rustc` | `rustc` | Basic rustc output filtering |

### Savings by command

| Command | Before | After | Savings |
|---------|-------:|------:|--------:|
| `cargo test` | 591 tokens | 5 tokens | **99.2%** |
| `go test ./...` | 689 tokens | 16 tokens | **97.7%** |
| `git log` | 371 tokens | 53 tokens | **85.7%** |
| `git status` | 112 tokens | 16 tokens | **85.7%** |
| `git diff` | 355 tokens | 66 tokens | **81.4%** |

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
```

### Sections

| Section | Required | Description |
|---------|----------|-------------|
| `name` | yes | Unique filter identifier |
| `version` | yes | Filter version (for compatibility) |
| `description` | no | Human-readable description |
| `match` | yes | When this filter applies |
| `inject` | no | Arguments to inject before execution |
| `pipeline` | yes | Ordered list of filter actions |
| `on_error` | no | Error behavior: `passthrough` (default) or `fail` |

### Match rules

- `command`: The base command (e.g., `git`, `go`)
- `subcommand`: The subcommand (e.g., `log`, `test`)
- `exclude_flags`: Skip this filter if any of these flags are present

### Inject rules

- `args`: Arguments to add to the command
- `defaults`: Default values for flags (only added if not already present)
- `skip_if_present`: Don't inject if any of these flags are already in the command

See [[Filter DSL Reference]] for the complete action reference.
