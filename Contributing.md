# Contributing

## Development setup

```bash
git clone https://github.com/edouard-claude/snip.git
cd snip
make build        # static binary (CGO_ENABLED=0)
make build-lite   # same, without SQLite tracking (-tags lite)
make test         # all tests with coverage
make test-race    # race detector
make test-install # shell tests for the install destination resolver
make verify       # run the inline tests: blocks of filters/*.yaml
make lint         # go vet + golangci-lint
make vulncheck    # govulncheck ./...
make install      # install the binary (see below)
```

### make ci

```bash
make ci           # test-race + verify + lint + vulncheck
```

This is the pre-PR gate: it runs the same four checks CI does, in one command. Run it before opening a PR.

One local-only gotcha: `make vulncheck` runs `govulncheck` against **your** toolchain, while CI pins the Go
version from `go.mod`. A stdlib CVE in the Go you happen to have installed fails `make ci` locally while CI
stays green. Upgrade your toolchain rather than working around it.

### make install

`make install` does not shell out to `go install`. It builds the binary and copies it to the destination
resolved by `scripts/install-path`: `$GOBIN` if set, otherwise `go env GOBIN`, otherwise the first entry of
`GOPATH` plus `/bin`. Set `GOBIN` to override. `make install-lite` does the same with the lite build, and
`make upgrade` / `make upgrade-lite` replace the `snip` already on your `PATH`.

### make lint

`make lint` is `go vet` plus golangci-lint at the version pinned in `.golangci-lint-version`. An installed
golangci-lint is reused **only** when its version matches that file exactly; otherwise the pinned version is
compiled and run through `go run`, which is slow the first time and then cached. You do not need to install it
yourself.

Requirements: Go 1.25.8+

## Adding a filter

The easiest way to contribute - no Go knowledge required. snip already has 132 filters, but there are always more tools to cover.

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

2. Add inline tests in the `tests:` section of your YAML file. Each test defines `input` and `expected` output.
   These inline blocks **are** the test suite for a filter: they are enforced in CI by the `Verify filters`
   step of `.github/workflows/ci.yaml`. The files in `tests/fixtures/` are a separate thing - captured raw
   command output used by the Go integration tests, not by filter tests.

```bash
make verify                    # run all filter tests
snip verify --require-all      # fail if any filter has no tests
```

**Use `make verify`, not `./snip verify`, while iterating.** `snip verify` runs the filters *embedded in the
binary* (`go:embed`), so a freshly edited YAML is invisible to it until you rebuild. `make verify` goes through
`go run ./cmd/snip verify`, which always compiles the current `filters/` directory. If you do reach for the
installed binary, run `make build` first.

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

See [[Filter DSL Reference]] for all 20 available pipeline actions.

## Code conventions

- **Language**: Code, comments, variable names, commits, and documentation in English
- **Commits**: Conventional prefixes - `fix:`, `feat:`, `docs:`, `test:`, `ci:`
- **Errors**: Context wrapping - `fmt.Errorf("operation: %w", err)`
- **Tests**: TDD workflow - write test first, implement, refactor
- **Lint**: Run `make lint` locally before pushing (0 issues required), or `make ci` for the full gate
- **Built-in commands**: When adding a new subcommand, add it to both the `switch` in `cli.go` AND `isBuiltInCommand` in `flags.go`

## Branch protection

The `master` branch requires:
- Pull request (no direct push)
- CI status checks passing: `test` (which also runs `make vet` and `make verify`), `lint` and `vulncheck`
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
