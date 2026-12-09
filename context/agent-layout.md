# The agent-separation layout's open items

harness.layout put every repository in the layout of architecture's
`principles/agent-separation.md`: `.agent/` with `.agent/state/`, Go tests in each package's
`test/`, `mise-tasks/` with an `agent` profile. These items remain, for go-maintenance's tasks
and v1.harness.layout-lint.

## Second mise profiles

claude-plugins' `mise.ci.toml` and ai-hosting's `mise.bench.toml` each add a mise profile beside
`agent`, which agent-separation.md's "A repository ships no profile beyond `agent`" forbids.
`plan go-maintenance` decided to allow a profile that holds only tools and is named for the
`MISE_ENV` that reads it; go-maintenance.foundations amends the page. The lint allows such a
profile, and a tool's `.state/` beside `.agent/state/`.

## Defects

- go-core and sqlate wait on CI inside `[remote] merge`, not through marathon 0.23.0's
  `[remote] checks` key.
- go-storage's container tasks and go-messaging's compose tasks, `up` and `down`, take no group,
  unlike release-and-ci.md's `db:up` and `db:down`.
- go-ai's `tools/infer/integration/harness.go` and docinfer's
  `cmd/docinfer/integration/run_test.go` read the root module's `integration/testdata` through
  `../../../`, across modules, and fail when it is absent; tests-and-docs.md, "The unit tier",
  says such a test skips.
- docproc's tooltest stand-ins break under `go test -cover`, and docproc's `tools/ooxml` currency
  reports the root's marathon pin as its own.
- go-web-service keeps the stale remote branches `origin/adopt` and `origin/architecture`.
- On the architect's machine, `/usr/bin/node` (v26.12.0) precedes mise's pinned 26.13.1 on PATH
  under `mise run`.
- macOS's bash 3.2 lacks `mapfile`, which capstone-mikoshi `web/`'s shell step uses, if Mikoshi
  supports macOS. Under bash before 4.1, an agent file task's `exec <step script> "$@"` under
  `set -u` may fail with "unbound variable" given no arguments; webappgen's tasks use
  `${1+"$@"}`, or no `"$@"`. Neither is verified on bash 3.2.
- docs-corpus's `email/generated/manifest.json` `note` says the generator runs as
  `MISE_ENV=fixtures mise run fixtures`, but docs-corpus has no `fixtures` profile or task.
- docs-corpus's probe minimums (`tools/coverage/probe`) restate the mise pins by hand, so a
  `mise run upgrade` that moves a conda tool or ImageMagick fails
  `TestMinimumsAreTheVersionsMisePins` until they're edited.
