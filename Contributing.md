# Contributing

## Development setup

```bash
git clone https://github.com/edouard-claude/snip.git
cd snip
make build        # static binary (CGO_ENABLED=0)
make test         # all tests with coverage
make test-race    # race detector
make lint         # go vet + golangci-lint
make install      # install to $GOPATH/bin
```

Requirements: Go 1.25+, golangci-lint

## Adding a filter

The easiest way to contribute - no Go knowledge required. snip already has 126 filters, but there are always more tools to cover.

1. Create a YAML file in `filters/`:

```yaml
name: "my-tool"
version: 1
description: "What this filter does"

match:
  command: "my-tool"
  subcommand: "run"
  exclude_flags: ["--verbose"]

pipeline:
  - action: "keep_lines"
    pattern: "^(PASS|FAIL|ERROR)"
  - action: "format_template"
    template: "{{.count}} results:\n{{.lines}}"

on_error: "passthrough"

tests:
  - name: "basic output"
    input: |
      PASS: test_one
      FAIL: test_two
      some noise
    expected: |
      2 results:
      PASS: test_one
      FAIL: test_two
```

2. Add inline tests in the `tests:` section of your YAML file. Each test defines `input` and `expected` output. Run them with:

```bash
snip verify                    # run all filter tests
snip verify --require-all      # fail if any filter has no tests
```

3. Test the filter end-to-end:

```bash
# Build with the new filter
make build

# Test the filter
./snip my-tool run

# Check the savings
./snip gain --history 1
```

4. Open a PR.

See [[Filter DSL Reference]] for all 19 available pipeline actions.

## Code conventions

- **Language**: Code, comments, variable names, commits, and documentation in English
- **Commits**: Conventional prefixes - `fix:`, `feat:`, `docs:`, `test:`, `ci:`
- **Errors**: Context wrapping - `fmt.Errorf("operation: %w", err)`
- **Tests**: TDD workflow - write test first, implement, refactor
- **Lint**: Run `golangci-lint run ./...` locally before pushing (0 issues required)
- **Built-in commands**: When adding a new subcommand, add it to both the `switch` in `cli.go` AND `isBuiltInCommand` in `flags.go`

## Branch protection

The `master` branch requires:
- Pull request (no direct push)
- CI status checks passing (`test` + `lint`)
- No force push, no deletion

Repository admins can bypass for config/docs changes.

## Release workflow

Uses GoReleaser + GitHub Actions. A push of any `v*` tag triggers CI:

1. `make test` passes
2. Commit with conventional prefix
3. Create annotated tag: `git tag -a v0.12.0 -m "feat: description"`
4. Push tag: `git push origin v0.12.0`
5. CI builds cross-platform binaries, creates GitHub release, updates Homebrew tap

### Semver

- **Patch** (`v0.11.1`): bug fixes
- **Minor** (`v0.12.0`): new features, backward-compatible
- **Major** (`v1.0.0`): breaking changes
