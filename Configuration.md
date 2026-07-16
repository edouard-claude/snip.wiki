# Configuration

## Config file

Optional TOML config at `~/.config/snip/config.toml`:

```toml
[tracking]
db_path = "~/.local/share/snip/tracking.db"
# track_unfiltered = true   # record commands that have no filter (see `snip gain --unfiltered`)

[display]
color = true
emoji = true
quiet_no_filter = false   # suppress "no filter" stderr messages
# summary = true           # prepend a "[snip: ...]" line showing which filter/args were applied

[filters]
dir = "~/.config/snip/filters"

# dir also accepts an array for multiple directories:
# dir = ["~/.config/snip/filters", "${env.PWD}/.snip"]

[filters.enable]
# git-diff = false         # disable a specific built-in filter

[tee]
enabled = true
mode = "failures"    # "failures" | "always" | "never"
max_files = 20
max_file_size = 1048576
# project_marker = ".git"  # write tee files to <repo-root>/.snip/tee/
```

View current config:

```bash
snip config
```

## Environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SNIP_DB_PATH` | Override tracking database path | `~/.local/share/snip/tracking.db` |

## Sections

### `[tracking]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `db_path` | string | `~/.local/share/snip/tracking.db` | Path to SQLite tracking database |
| `track_unfiltered` | bool | `false` | Record commands that ran with no matching filter (base command + invocation only, never output bytes), with 14-day retention. View with `snip gain --unfiltered`. Opt-in; inert on lite builds |

### `[display]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `color` | bool | `true` | Enable colored output (auto-detected via TTY) |
| `emoji` | bool | `true` | Enable emoji in output |
| `quiet_no_filter` | bool | `false` | Suppress "no filter" messages on stderr |
| `summary` | bool | `false` | Prepend a `[snip: <filter> v<N> \| +injected-args \| pipeline>actions]` line to filtered output so the LLM understands what snip changed. Strictly additive: only added when token savings exceed its cost (output never exceeds the raw command output) and the filtered result has at least 3 lines. Skipped in ultra-compact mode |

### `[filters]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `dir` | string or array | `~/.config/snip/filters` | Directory (or directories) for custom user filters |
| `enable.<name>` | bool | `true` | Enable/disable individual filters by name |

User filters in this directory take priority over built-in ones. If a user filter has the same `name` as a built-in filter, the user filter wins.

When `dir` is an array, later directories take priority over earlier ones:

```toml
[filters]
dir = [
    "~/.config/snip/filters",
    "${env.PWD}/.snip",
]
```

### Environment variable expansion

All path values support `${env.VAR}` syntax to reference environment variables. Tilde expansion (`~/`) is also supported.

### `[tee]`

The tee system saves raw command output for debugging. If a filter produces unexpected results, you can inspect the original output.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable tee output saving |
| `mode` | string | `failures` | When to save: `failures`, `always`, `never` |
| `max_files` | int | `20` | Maximum number of tee files to keep |
| `max_file_size` | int | `1048576` | Maximum size per tee file (bytes) |
| `project_marker` | string | (unset) | File or directory name (e.g. `.git`) to look for by walking up from the working directory. If found in directory `D`, tee files are written to `D/.snip/tee/` instead of the global directory. A `.gitignore` is created in that directory so logs are never committed. Falls back to the global directory when the marker is not found or the project directory is not writable |

Tee files are saved to `~/.local/share/snip/tee/` by default. The `SNIP_TEE_DIR` environment variable overrides both the global directory and `project_marker`; `SNIP_TEE=0` disables tee for a single invocation.
