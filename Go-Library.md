# Go Library

Since v0.27.0, snip's filters can be used from a Go program that captures command output itself, without
proxying the command through the `snip` binary.

> **Experimental.** `pkg/filter` and `pkg/engine` may change in a minor release until snip reaches v1.
> Pin the module version if that matters.

## Packages

| Package | What it does |
|---------|--------------|
| `github.com/edouard-claude/snip/filters` | The built-in filter set, embedded as `filters.FS` (stdlib only) |
| `github.com/edouard-claude/snip/pkg/filter` | Parse YAML filters, merge user directories, resolve the filter for a command line |
| `github.com/edouard-claude/snip/pkg/engine` | Run a filter's pipeline over a string |

```go
import (
	"github.com/edouard-claude/snip/filters"
	"github.com/edouard-claude/snip/pkg/engine"
	"github.com/edouard-claude/snip/pkg/filter"
)

all, err := filter.LoadAll(filters.FS, []string{dir}) // built-in set + your dirs, merged by name
f, ok := filter.Lookup(all, "git", []string{"-C", "../repo", "status"})
if !ok {
	// no filter: use the raw output
}
out, err := engine.Apply(f, rawStdout)
```

## API

```go
// pkg/filter
type Filter                                      // the same type the binary uses
func LoadEmbedded(fsys fs.FS) ([]Filter, error)
func LoadUserFilters(dir string) ([]Filter, error)
func LoadAll(fsys fs.FS, userDirs []string) ([]Filter, error)
func Lookup(filters []Filter, command string, args []string) (*Filter, bool)
func LookupWithPrefixes(filters []Filter, prefixes []string, command string, args []string) (*Filter, bool)

// pkg/engine
func Apply(f *Filter, input string) (string, error)
```

- `LoadAll` merges by name: a later directory overrides an earlier one, and any user filter overrides the
  built-in filter of the same name. Loading `LoadEmbedded` and `LoadUserFilters` separately and concatenating
  them does not give you that override.
- `LoadAll` enforces the trust store: a directory outside `~/.config/snip` is project-local, and its files load
  only once `snip trust` has hashed them into `~/.config/snip/trusted.json`. There is no way to pass another
  store.
- `Lookup` resolves the way the binary does: transparent runner prefixes are unwrapped (`uv run pytest`
  resolves to the pytest filter) and global options before the subcommand are skipped (`git -C <dir> status`
  resolves to git-status). See [[Integration]] for both rules.
- `LookupWithPrefixes` adds your own prefixes on top of the built-in ones, as the `transparent_prefixes`
  config key does (e.g. `"docker exec ctr"`).

## Arguments are yours to supply

The CLI runs the command and injects the flags a filter is written for: `git-status` gets `--porcelain`,
`pytest` gets `--tb=line -q`. The library runs nothing, so it injects nothing.

Read `Filter.Inject` for the arguments the CLI would add, and run the command with them yourself. Otherwise
`engine.Apply` receives output its pipeline was not written for.

Resolve the filter from the command line **as typed**, not from the one you are about to run: `git-status`
excludes its own injected flag, so `git status` matches and `git status --porcelain` does not.

## What `Apply` does not do

`engine.Apply` is the pipeline only:

- no process is started, nothing is printed, nothing is tracked
- no summary line is prepended
- the CLI's "the filter emptied the output, so print the raw text" fallback is not applied
- on error (unknown action, rejected parameter) the returned text is empty: fall back to your raw input, as
  the CLI does

Pass the streams the filter selects: stdout, then stderr for a filter that lists both.

## Not covered

- Config files: overrides, global limits, bypass lists, per-filter enable
- `npm test` / `npm run <script>` resolution (it reads `package.json` from the working directory)
- `snip.Run`'s CLI semantics: `snip.Run(os.Args)` remains the way to embed the whole binary

## Dependencies

`filters` + `pkg/filter` + `pkg/engine` link the standard library and the YAML parser: no SQLite.

The root `snip` package links the CLI and, through the tracker, the pure-Go SQLite driver. That includes
`snip.EmbeddedFilters`, which only re-exports `filters.FS`: import `filters` directly when you want the
filters alone.

## Upgrading from v0.26

`snip.EmbeddedFilters` now holds the filters at the root of the filesystem: `git-log.yaml` instead of
`filters/git-log.yaml`. Code that reads it directly (`ReadDir("filters")`, `ReadFile("filters/...")`) must
drop the `filters/` prefix. `snip.Run` and the CLI are unaffected.
