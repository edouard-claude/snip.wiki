# Gain Dashboard

The gain dashboard tracks token savings across all snip-filtered commands.

> `snip gain` and `snip cc-economics` read the SQLite tracking database, so both require the **full build**. A
> binary built with `-tags lite` has no SQLite driver and refuses explicitly rather than showing an empty
> report: `gain requires full build (this binary was built with -tags lite)`. See [[Installation]].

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

## Full command names

```bash
snip gain --no-truncate
```

Command names are shortened to fit the table by default. `--no-truncate` prints them in full. It applies to
every command-listing view: the default dashboard, `--top`, `--history` and `--unfiltered`.

## Monthly projection

```bash
snip gain --quota
```

Appends a projection block: it averages the tokens saved per day over the last 30 recorded days, extrapolates
to a 30-day month, and prices that at each model tier. The tiers are the same table `cc-economics` uses
(see [Pricing tiers](#pricing-tiers)), so an `[economics.tiers]` override applies to both.

```
  Monthly projection (based on last 30 days):
    Tokens saved/month    ~2.1M
    Haiku savings         $2.10/month
    Sonnet savings        $6.30/month
    Opus savings          $10.5/month
    Fable savings         $21.0/month
  Assumes saved tokens are input tokens (filtered output fed back to LLM context).
```

`--quota` is a modifier, not a view: combine it with `--daily`, `--weekly`, `--monthly` or `--top` and the
projection is appended to that report. It is silently skipped when no daily data exists yet.

## Financial impact

```bash
snip cc-economics
```

Where `--quota` projects forward, `cc-economics` prices what you have already saved. It converts the
cumulative token count into dollars at each API tier:

```
  snip cc-economics - token savings cost analysis

  Total tokens saved        2.3M

  Estimated savings by model tier:
    Haiku    $2.30
    Sonnet   $6.90
    Opus     $11.5
    Fable    $23.0

  Based on 128 filtered commands over 14 days.
  Assumes saved tokens are input tokens (filtered output fed back to LLM context).
```

Restrict the report to one tier:

```bash
snip cc-economics --tier haiku
snip cc-economics --tier opus
```

Any other value is rejected with the list of valid names: `unknown tier "gpt" (valid: haiku, sonnet, opus, fable)`.

### Pricing tiers

The built-in defaults are current Anthropic list prices, $ per 1M input tokens (as of 2026-08):

| Tier | Price per 1M input tokens |
|------|---------------------------|
| Haiku | $1.00 |
| Sonnet | $3.00 |
| Opus | $5.00 |
| Fable | $10.00 |

Override them with your own tiers (negotiated rates, other providers) in `config.toml` — names are free-form,
rows sort by ascending price, and `--tier` accepts any configured name:

```toml
[economics.tiers]
haiku = 1.00
negotiated_opus = 3.10
```

`snip init` seeds a commented `[economics.tiers]` template in the user config so the knob is discoverable
(real Anthropic prices when installing for claude-code, a generic template for other agents). The estimate
assumes every saved token would have entered the model as an input token, which is what happens when filtered
command output is fed back into the context.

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

- Commands with 0 input tokens are skipped
- Passthrough commands (no matching filter) are not recorded **unless** `[tracking] track_unfiltered = true`
  is set in `config.toml`. It is `false` by default; turning it on is what populates
  `snip gain --unfiltered`. Only the invocation is recorded - base command, full command line, timestamp -
  never the command's output, and no token counts (there is nothing to compare against without a filter).
