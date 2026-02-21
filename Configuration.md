# Configuration

## Config file

Optional TOML config at `~/.config/snip/config.toml`:

```toml
[tracking]
db_path = "~/.local/share/snip/tracking.db"

[display]
color = true
emoji = true

[filters]
dir = "~/.config/snip/filters"

[tee]
enabled = true
mode = "failures"    # "failures" | "always" | "never"
max_files = 20
max_file_size = 1048576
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

### `[display]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `color` | bool | `true` | Enable colored output (auto-detected via TTY) |
| `emoji` | bool | `true` | Enable emoji in output |

### `[filters]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `dir` | string | `~/.config/snip/filters` | Directory for custom user filters |

User filters in this directory take priority over built-in ones. If a user filter has the same `name` as a built-in filter, the user filter wins.

### `[tee]`

The tee system saves raw command output for debugging. If a filter produces unexpected results, you can inspect the original output.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | `true` | Enable tee output saving |
| `mode` | string | `failures` | When to save: `failures`, `always`, `never` |
| `max_files` | int | `20` | Maximum number of tee files to keep |
| `max_file_size` | int | `1048576` | Maximum size per tee file (bytes) |

Tee files are saved to `~/.local/share/snip/tee/`.
