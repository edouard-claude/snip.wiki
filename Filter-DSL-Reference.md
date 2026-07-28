# Filter DSL Reference

snip provides **19 built-in pipeline actions**. Actions execute in order - the output of one feeds into the next.

## Line filtering

### `keep_lines`

Keep only lines matching a regex pattern.

```yaml
- action: "keep_lines"
  pattern: "^(ok|FAIL|---)"
```

### `remove_lines`

Remove lines matching a regex pattern.

```yaml
- action: "remove_lines"
  pattern: "^\\s*$"
```

### `truncate_lines`

Truncate each line to a maximum character length.

```yaml
- action: "truncate_lines"
  max: 120
  ellipsis: "..."    # default: "..."
```

### `strip_ansi`

Remove ANSI escape codes (colors, formatting).

```yaml
- action: "strip_ansi"
```

### `head`

Keep the first N lines. Appends an overflow message if truncated.

```yaml
- action: "head"
  n: 50
  overflow_msg: "+N more lines"    # optional custom message
```

### `tail`

Keep the last N lines. Prepends an overflow message when earlier lines were dropped.

```yaml
- action: "tail"
  n: 20
  overflow_msg: "+N earlier lines"   # optional custom message
```

### `truncate_bytes`

Cap the total output at N bytes, cutting on a UTF-8 rune boundary and appending a marker. The marker is
paid for out of the budget, so the result never exceeds `max`. Reachable through the global
`filters.global.max_output_bytes` setting as well as directly.

```yaml
- action: "truncate_bytes"
  max: 4096
  overflow_msg: "... truncated at N bytes"   # optional custom message
```

## Grouping and deduplication

### `group_by`

Group lines by a regex capture group.

```yaml
- action: "group_by"
  pattern: "^(.{2})"
  format: "{{.Key}} ({{.Count}} files)"
  top: 10    # optional: limit to top N groups
  append: true    # optional: keep original lines, add groups at the end
```

Template variables: `.Key` (capture group value), `.Count` (number of matches).

By default, `group_by` replaces the input lines with the group summary. Set `append: true` to keep the original lines and append the summary at the end (useful for adding a footer like an extension breakdown).

### `dedup`

Deduplicate lines. Optional normalization patterns for fuzzy dedup.

```yaml
- action: "dedup"
  normalize:
    - "\\d+"           # treat all numbers as identical
  top: 20              # optional: limit to top N unique lines
```

## JSON processing

### `json_extract`

Extract specific fields from JSON objects.

```yaml
- action: "json_extract"
  fields: ["name", "status", "duration"]
  format: "{{.name}} - {{.status}}"    # optional Go template
```

### `json_schema`

Infer and output the schema of a JSON object.

```yaml
- action: "json_schema"
  max_depth: 3
```

### `ndjson_stream`

Process newline-delimited JSON (one JSON object per line).

```yaml
- action: "ndjson_stream"
  group_by: "Package"
  format: "{{.Key}}: {{.Count}} events"
```

## Pattern extraction

### `regex_extract`

Extract regex capture groups with optional format string.

```yaml
- action: "regex_extract"
  pattern: "^(\\w+)\\s+(\\d+)\\s+(.*)"
  format: "$1: $3 ($2)"
```

Format uses `$0` for full match, `$1`, `$2`, etc. for capture groups.

### `state_machine`

Multi-state line processing with transitions.

```yaml
- action: "state_machine"
  states:
    start:
      until: "^FAIL"
      keep: "^(ok|FAIL)"
      next: "capturing"
    capturing:
      until: "^ok"
      next: "start"
```

Each state has:
- `until`: Regex that triggers transition to `next` state (transition line is skipped)
- `keep`: Regex filter for lines in this state (if omitted, all lines are kept)
- `next`: State to transition to

## Aggregation and formatting

### `aggregate`

Count occurrences of patterns.

```yaml
- action: "aggregate"
  patterns:
    passed: "^ok"
    failed: "^FAIL"
  format: "{{.passed}} passed, {{.failed}} failed"
  append: true    # optional: keep original lines, add counts at the end
```

By default, `aggregate` **replaces** the input lines with the count summary. Set `append: true` to keep
the original lines and append the summary at the end.

> Forgetting `append: true` is the single most common filter bug in this project: three bundled filters
> shipped printing a correct count and no content. See [[Filters]] for the pattern and how to avoid the
> follow-on trap of stripping the appended summary with a stage that also eats the payload.

### `format_template`

Apply a Go template to the accumulated output.

```yaml
- action: "format_template"
  template: "{{.count}} items:\n{{.lines}}"
```

Template variables: `.count` (line count), `.lines` (all lines joined by newline), `.groups` (from group_by), `.stats` (from aggregate).

### `compact_path`

Shorten file paths by stripping a leading `src/`, `lib/`, `internal/`, `pkg/` or `vendor/` segment.

```yaml
- action: "compact_path"
```

> **The result may not resolve from the working directory, and carries no marker saying so.**
> `internal/soak/report.go` comes out as `soak/report.go`, which `ENOENT`s when opened, and a consumer
> cannot tell a compacted path from a real one. **No bundled filter uses this action**: it was removed
> from all 28 that declared it, because a path an agent cannot open costs a whole extra tool round-trip,
> which is more expensive than the few characters compaction saves. Use it only for paths that are
> display-only.

## Text replacement

### `replace`

Regex find and replace on each line.

```yaml
- action: "replace"
  pattern: "\\s{2,}"
  replacement: " "
```

Uses Go's `regexp.ReplaceAllString`. The `replacement` string supports backreferences (`$1`, `$2`, etc.).

## Conditional actions

### `match_output`

If the full output matches a pattern, replace it with a short message. Useful for collapsing success output to a single word.

```yaml
- action: "match_output"
  pattern: "^\\s*$"
  message: "ok"
  unless: "error|FAIL"    # optional: skip replacement if this matches
```

- `pattern`: If this matches the joined output, replace with `message`
- `message`: Replacement text (default: `"ok"`)
- `unless`: If this matches, pass through unchanged (takes priority over `pattern`)

### `on_empty`

Return a message if the pipeline output is empty (all lines are blank or whitespace).

```yaml
- action: "on_empty"
  message: "ok"
```

Useful for commands like `git add` that produce no output on success.

## Error handling

Each filter has an `on_error` field:

- `passthrough` (default): If the filter fails, output the raw command result
- `fail`: Propagate the error

Filters should always prefer `passthrough` to ensure graceful degradation.

## Inline tests

Filters can include inline test cases that are run with `snip verify`:

```yaml
tests:
  - name: "empty input returns ok"
    input: ""
    expected: |
      ok
  - name: "error passthrough"
    input: |
      fatal: not a git repository
    expected: |
      fatal: not a git repository
```

Run all tests:

```bash
snip verify                    # run all filter tests
snip verify --require-all      # fail if any filter has no tests
```
