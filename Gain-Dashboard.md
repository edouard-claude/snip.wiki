# Gain Dashboard

The gain dashboard tracks token savings across all snip-filtered commands.

## Default view

```bash
snip gain
```

Shows the full dashboard: summary KPIs, 14-day sparkline trend, and top 10 commands by tokens saved.

```
  snip — Token Savings Report
  ══════════════════════════════

  Commands filtered     128
  Tokens saved          2.3M
  Avg savings           99.8%
  Efficiency            Elite
  Total time            725.9s

  ███████████████████░ 100%

  14-day trend  ▁█▇

  Top commands by tokens saved

  Command                    Runs  Saved   Savings  Impact
  ─────────────────────────  ────  ──────  ───────  ────────────
  go test ./...              8     806.2K  99.8%    ████████████
  go test ./pkg/...          3     482.9K  99.8%    ███████░░░░░
  go test ./... -count=1     3     482.0K  99.8%    ███████░░░░░
```

## Summary KPIs

| KPI | Description |
|-----|-------------|
| **Commands filtered** | Total number of commands that went through a snip filter |
| **Tokens saved** | Cumulative tokens eliminated (input - output) |
| **Avg savings** | Weighted average: `SUM(saved) / SUM(input) * 100` |
| **Efficiency** | Tier label based on avg savings |
| **Total time** | Cumulative execution time of all filtered commands |

### Efficiency tiers

| Tier | Threshold |
|------|-----------|
| Elite | >= 90% |
| Great | >= 70% |
| Good | >= 50% |
| Fair | >= 30% |
| Low | < 30% |

Savings percentages are color-coded in TTY: green (>= 70%), yellow (>= 30%), red (< 30%).

## Period breakdowns

```bash
snip gain --daily           # daily breakdown (last 7 days)
snip gain --weekly          # weekly breakdown (last 8 weeks)
snip gain --monthly         # monthly breakdown (last 6 months)
```

Each shows a table with period, command count, input/output tokens, saved tokens, and savings percentage.

## Top commands

```bash
snip gain --top 10          # top N commands by tokens saved (default: 10)
```

Ranks commands by total tokens saved. The **Impact** bar shows each command's savings relative to the top command.

## Unfiltered commands

```bash
snip gain --unfiltered 10   # most frequent commands with no matching filter (default: 10)
```

Surfaces filter-coverage gaps: commands you run often that pass through snip with **no matching filter at all**. Ranked by run count (descending), it tells you where writing a new filter would pay off most.

```
  Unfiltered commands by frequency

  Command                    Runs  Frequency     Last seen
  ─────────────────────────  ────  ────────────  ───────────────────
  kubectl get pods           42    ████████████  2026-06-26 14:02:11
  terraform plan             27    ███████░░░░░  2026-06-26 11:48:03
  docker compose logs        15    ████░░░░░░░░  2026-06-25 19:30:57
```

Requires `track_unfiltered` to be enabled in `config.toml`:

```toml
[tracking]
track_unfiltered = true
```

If nothing has been recorded yet (the option is off or no unfiltered commands ran), the table is replaced by a hint to enable `[tracking] track_unfiltered = true`.

## Command history

```bash
snip gain --history 20      # last N filtered commands
```

Shows individual command executions with input, output, savings, and execution time.

## Export

```bash
snip gain --json            # full report as JSON (summary + daily + by_command)
snip gain --csv             # daily stats as CSV
```

JSON output includes `summary`, `daily`, and `by_command` sections. Useful for feeding into dashboards or scripts.

## Tracking database

Savings are stored in SQLite at `~/.local/share/snip/tracking.db` (configurable via `SNIP_DB_PATH` env var or `config.toml`).

Records older than 90 days are automatically cleaned up.

### What's tracked

Each filtered command records:
- Original command and snip command
- Input tokens (before filtering)
- Output tokens (after filtering)
- Saved tokens and savings percentage
- Execution time in milliseconds
- Timestamp

### What's NOT tracked

- Passthrough commands (no matching filter) are not recorded
- Commands with 0 input tokens are skipped
