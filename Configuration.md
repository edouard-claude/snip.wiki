# Configuration

## Config file

Optional TOML config at `~/.config/snip/config.toml` (override the path with the `SNIP_CONFIG` environment variable):

```toml
# mode = "user"              # only meaningful in a project .snip/config.toml, see below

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

[filters.enable]
# git-diff = false         # disable a specific built-in filter

[filters.global]
# max_output_bytes = 65536 # hard cap on the bytes any filter emits

[filters.override.dotnet-test]
# head = 200               # raise dotnet-test's line cap without rewriting its YAML

[filters.bypass]
# commands = ["dotnet publish"]  # always run these unfiltered

[tee]
enabled = true
mode = "failures"    # "failures" | "always" | "never"
max_files = 20
max_file_size = 1048576
# project_marker = ".git"  # write tee files to <repo-root>/.snip/tee/
```

View the **effective merged** config (v0.25.0+):

```bash
snip config
```

The output starts with a `sources:` header listing each layer of the cascade `plugin < user < project` with its file path and whether it was applied or ignored (untrusted, invalid TOML, not found), followed by every effective setting: `mode`, `tracking.*`, `display.*`, `filters.*` (including `global`, `override`, `bypass`, `transparent_prefixes`), `tee.*` and `economics.tiers`.

```
sources:
  user: /home/me/.config/snip/config.toml (applied)
  project: /repo/.snip/config.toml (ignored: untrusted, run 'snip trust /repo/.snip/config.toml')

mode: user
...
```

Note: a trusted layer containing invalid TOML is skipped with a warning instead of failing the load; the `sources:` line points at the broken file. Before v0.25.0, `snip config` printed a subset of the user-level config only.

## Environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SNIP_CONFIG` | Override the config file path | `~/.config/snip/config.toml` |
| `SNIP_DB_PATH` | Override tracking database path | `~/.local/share/snip/tracking.db` |
| `SNIP_TEE_DIR` | Override the tee output directory (wins over `project_marker`) | `~/.local/share/snip/tee/` |
| `SNIP_TEE=0` | Disable tee for a single invocation | unset |
| `SNIP_HOOK_AUDIT=1` | Log hook rewrite decisions (view with `snip hook-audit`) | unset |
| `CLAUDE_CONFIG_DIR` | Where `snip init`, `snip discover` and `snip learn` look for Claude Code data | `~/.claude` |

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
| `transparent_prefixes` | array | `[]` | Extra runner prefixes to strip before matching (e.g. `"docker exec mycontainer"`). Built-in prefixes are always active: `uv run`, `poetry run`, `pdm run`, `pipenv run`, `rye run`, `hatch run`, and the shell wrappers `noglob`, `nocorrect`, `command`, `exec` |

User filters in this directory take priority over built-in ones. If a user filter has the same `name` as a built-in filter, the user filter wins.

When `dir` is an array, later directories take priority over earlier ones:

```toml
[filters]
dir = [
    "~/.config/snip/filters",
    "${env.PWD}/.snip",
]
```

> **Known limitation:** when `filters.dir` is an array, the `[filters.global]`,
> `[filters.override]`, `[filters.bypass]` and `transparent_prefixes` settings of the
> same file are currently lost (the array form goes through a fallback parser that
> only reads `dir` and `enable`). Keep `dir` as a single string if you rely on those
> sections, until this is fixed.

**Trust required outside `~/.config/snip/`:** filters in any other directory (such as a project's `.snip/`) are skipped with a warning until you approve them once:

```bash
snip trust ${PWD}/.snip      # pins each .yaml file's SHA-256 in ~/.config/snip/trusted.json
```

Editing a trusted file invalidates its hash; run `snip trust` again after changes. `snip untrust` removes entries.

### `[filters.global]`

Safety caps appended to the end of every matched filter's pipeline, on top of whatever the filter already does. All default to 0, meaning off.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `max_lines` | int | `0` | Cap the number of lines (`head`), announcing what was dropped |
| `max_line_length` | int | `0` | Cap the length of each line (`truncate_lines`), with an ellipsis |
| `max_output_bytes` | int | `0` | Cap the total bytes (`truncate_bytes`), with a marker paid for out of the budget |

```toml
[filters.global]
max_output_bytes = 65536
```

These caps are appended unconditionally: they run after the filter's own stages, so they can only tighten output, never loosen a filter's own `head` or `truncate`. To relax a specific filter, use `[filters.override.<name>]`.

### `[filters.override.<name>]`

Adjust a single filter without replacing its YAML file. `head`, `tail`, `truncate_lines`, `keep_lines` and
`remove_lines` update the corresponding stage's parameter when the filter declares it, and are appended as a
new stage when it does not. `stream_mode = "full"` skips the whole pipeline for that filter (raw output).

```toml
[filters.override.dotnet-test]
head = 500                  # this solution runs thousands of tests

[filters.override.rg]
head = 200
```

> Override values must be positive: `head = 0` is ignored, it does not remove the
> filter's truncation. For unlimited output from one filter, use `stream_mode = "full"`.

### `[filters.bypass]`

Commands that always run unfiltered, checked before any filter lookup (prefix match on the full command). Also honored for the inner command of a transparent runner prefix.

```toml
[filters.bypass]
commands = ["dotnet publish", "git archive"]
```

### `[economics.tiers]`

Pricing tiers for `snip cc-economics` and `snip gain --quota`, as free-form `name = price` pairs ($ per 1M input tokens). When the
section is absent, built-in defaults apply (current Anthropic list prices: haiku 1.00, sonnet 3.00,
opus 5.00, fable 10.00). Set your negotiated or provider-specific rates:

```toml
[economics.tiers]
haiku = 1.00
negotiated_opus = 3.10
```

`snip init` appends a commented template to the user config when none exists. User-level only (not merged
from plugin or project layers).

### Environment variable expansion

`tracking.db_path` and `filters.dir` support `${env.VAR}` syntax to reference environment variables. Tilde expansion (`~/`) is applied after env var expansion.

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

## Project configuration

A repository can ship its own `.snip/config.toml`. snip walks up from the working directory and uses the first one it finds. Two conditions for it to take effect:

1. **Trust it once** (it is ignored silently otherwise). `snip trust` without arguments only scans `.snip/filters/*.yaml`, so the config file must be named explicitly:

   ```bash
   snip trust .snip/config.toml
   ```

2. **Declare `mode = "project"`** inside the project file itself. `mode` is only read from the project file; setting it in the user config has no effect.

```toml
# .snip/config.toml — checked into the repo
mode = "project"

[filters.override.dotnet-test]
head = 500

[filters.bypass]
commands = ["dotnet publish"]
```

Merge rules:

| Keys | Behavior |
|------|----------|
| `filters.enable`, `filters.global`, `filters.override` | Project wins over user, key by key, only when `mode = "project"` |
| `filters.bypass.commands` | Always concatenated (user + project), regardless of mode |
| `tracking`, `display`, `tee`, `filters.dir`, `transparent_prefixes` | User-level only; the project file's values are ignored |

Typical corporate setup: shared defaults live in the repo's `.snip/config.toml`, personal tweaks stay in `~/.config/snip/config.toml`.

## Plugin configuration

An agent plugin (for example a Claude Code plugin) can ship a snip config that applies as the **base** of the cascade `plugin < user < project`. The plugin's hook exports:

```bash
SNIP_PLUGIN_CONFIG=${CLAUDE_PLUGIN_ROOT}/snip/config.toml
```

Rules:

| Aspect | Behavior |
|--------|----------|
| Scope | Filter sections only: `filters.enable`, `filters.global`, `filters.override`, `filters.bypass`, `transparent_prefixes`, `filters.dir` |
| Precedence | Lowest layer: any key the user or the project sets wins over the plugin |
| `filters.dir` | Plugin directories load before user directories, so user filters override plugin filters by name. A relative entry (e.g. `dir = "filters"`) resolves against the TOML's own directory, so the file needs no environment variable |
| `filters.bypass`, `transparent_prefixes` | Accumulate across all layers |
| Trust | The file must be approved once: `snip trust <path>` (same for the plugin's filters directory). Untrusted, unreadable or invalid layers are skipped with a stderr warning naming the command to run |
| Environment | The variable only needs to exist in the **hook's** environment: rewritten commands embed the path as a `--plugin-config <path>` flag, so the agent's shell needs no special setup |
| Absent | `SNIP_PLUGIN_CONFIG` unset means zero change and zero cost |

A plugin typically runs the `snip trust` commands from a session-start hook, so plugin updates re-trust automatically. Available since [#167](https://github.com/edouard-claude/snip/pull/167) and [#170](https://github.com/edouard-claude/snip/pull/170) (issue [#157](https://github.com/edouard-claude/snip/issues/157)).

Minimal plugin layout, as validated end to end:

```
my-plugin/
  .claude-plugin/plugin.json
  hooks/hooks.json          # PreToolUse: SNIP_PLUGIN_CONFIG="${CLAUDE_PLUGIN_ROOT}/snip/config.toml" snip hook
  hooks/session-start.sh    # snip trust the config.toml and filters/ (re-runs on every update)
  snip/config.toml          # [filters] dir = "filters" + overrides/bypass
  snip/filters/*.yaml       # the plugin's own filters
```
