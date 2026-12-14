# The agent-separation layout's defects

harness.layout put every repository in the layout of architecture's
`principles/agent-separation.md`: `.agent/` with `.agent/state/`, Go tests in each package's
`test/`, `mise-tasks/` with an `agent` profile. These defects remain.

## Defects

- On the architect's machine, `/usr/bin/node` (v26.12.0) precedes mise's pinned 26.13.1 on PATH
  under `mise run`.
- The shared `scripts/currency.sh` fails in every mode under macOS's bash 3.2, which lacks
  `mapfile`: in sqlate, each copy, and docs-corpus's and capstone-mikoshi's variants. Their
  `upgrade` mode, docproc's `scripts/currency.sh` and `tools/currency.sh`, and capstone-bunrei's
  `scripts/currency-dockerfile.sh` run `sed -i -E`, which BSD sed is expected to reject, untested.
  The fix starts in sqlate's script, and each copy takes it. Check bash 3.2 behavior in the
  `bash:3.2.57-alpine3.25` container. A plain `"$@"` under `set -u` forwards no arguments correctly
  there, so a task needs no `${1+"$@"}`.
- docproc's `tools/currency.sh` and `tools/mail`'s `currency` and `upgrade` tasks match a hold's
  name as a regular expression; `scripts/currency.sh` matches it literally.
- The web repositories' currency says nothing when the chrome-headless-shell pin is ahead of the
  Stable channel, since `mise outdated` reports only older pins.
- go-web-service's slab prints the NATS URL whole in its connection errors
  (`tools/slab/events/broker.go`), any credentials in it included, and has no flags for the
  credentials go-messaging/nats v0.11.0 takes.
- go-web-service's Grafana, for local development, gives anonymous users the Admin role
  (`compose/grafana/Dockerfile`). The fix is a sign-in: Grafana is ending every anonymous role but
  Viewer, Viewer can't use Explore, and `viewers_can_edit` is deprecated too.
- webappgen's `inject service-app` anchors on go-web-sdk-template's exact tool versions
  (`internal/serviceapp/config.go`), so it refuses a service that has run `mise run upgrade`.
- webappgen's starter `scripts/currency.sh`, which every written project gets, ignores a failed
  lookup of typescript-eslint's peer range or vite's rolldown range, each nested in another lookup.
- capstone-bunrei's check runs no shellcheck and no shell tests, though it has
  `scripts/currency-dockerfile.sh` of its own.
