# Filter DSL Reference

snip provides 16 built-in pipeline actions. Actions execute in order — the output of one feeds into the next.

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
```

### `strip_ansi`

Remove ANSI escape codes (colors, formatting).

```yaml
- action: "strip_ansi"
```

### `head`

Keep the first N lines.

```yaml
- action: "head"
  count: 50
```

### `tail`

Keep the last N lines.

```yaml
- action: "tail"
  count: 20
```

## Grouping and deduplication

### `group_by`

Group lines by a regex capture group.

```yaml
- action: "group_by"
  pattern: "^(.{2})"
  format: "{{.Key}} ({{.Count}} files)"
```

Template variables: `.Key` (capture group value), `.Count` (number of matches), `.Lines` (matched lines).

### `dedup`

Deduplicate lines. Optional normalization pattern for fuzzy dedup.

```yaml
- action: "dedup"
  normalize: "\\d+"    # treat all numbers as identical
```

## JSON processing

### `json_extract`

Extract specific fields from JSON objects.

```yaml
- action: "json_extract"
  fields: ["name", "status", "duration"]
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

Extract named or indexed regex capture groups.

```yaml
- action: "regex_extract"
  pattern: "^(\\w+)\\s+(\\d+)\\s+(.*)"
  template: "{{.1}}: {{.3}} ({{.2}})"
```

### `state_machine`

Multi-state line processing with transitions.

```yaml
- action: "state_machine"
  initial: "scanning"
  states:
    scanning:
      - pattern: "^FAIL"
        transition: "capturing"
        emit: true
    capturing:
      - pattern: "^ok|^FAIL"
        transition: "scanning"
        emit: true
      - pattern: ".*"
        emit: true
```

## Aggregation and formatting

### `aggregate`

Count occurrences of patterns.

```yaml
- action: "aggregate"
  patterns:
    passed: "^ok"
    failed: "^FAIL"
  template: "{{.passed}} passed, {{.failed}} failed"
```

### `format_template`

Apply a Go template to the accumulated output.

```yaml
- action: "format_template"
  template: "{{.count}} items:\n{{.lines}}"
```

Template variables: `.count` (line count), `.lines` (all lines joined), `.line_list` (lines as array).

### `compact_path`

Shorten file paths by stripping common prefixes (`src/`, `lib/`, `internal/`, `pkg/`, `vendor/`).

```yaml
- action: "compact_path"
```

## Error handling

Each filter has an `on_error` field:

- `passthrough` (default): If the filter fails, output the raw command result
- `fail`: Propagate the error

Filters should always prefer `passthrough` to ensure graceful degradation.
