# Naming

How the organization is named in prose and where repository naming is defined.

## The organization

In prose the organization is Standards Lab. The lowercase `standards-lab` is the GitHub slug, and
it belongs only where an identifier is required: URLs, module paths, repository names, and tags.

Write "Go reference libraries for Standards Lab". The forms "the standards lab" and
"standards-lab" do not belong in prose.

This applies everywhere the organization is written about: the profiles, the repository READMEs
and changelogs, license notices, GitHub repository descriptions, and the context notes.

The same pattern names the standards: Go Elemental in prose, `go-elemental` where an identifier
is required. A standard's name carries the architecture it implements — Go Elemental is the Go
implementation of the Elemental Architecture — not an inherited property of that architecture. A
framework-heavy Go standard would not be a competing implementation of Elemental; it would not
implement Elemental at all.

## Repositories

Repository, module, package, and tag naming is documented in the architecture repository:
[topology and naming](https://github.com/standards-lab/architecture/blob/main/standards/go-elemental/principles/topology-and-naming.md),
under the Go Elemental standard. How focused reference architectures are named is not yet a
convention; the first spin-off settles it.

## Capstones

A capstone is an application that brings the workspace's libraries together end to end, built
after the experiments and libraries it needs. It is a workspace convention, not a marathon
concept; a marathon proposal waits until the first capstone ships.

- **The goal** is `capstone.<slug>`, under the `capstone` container goal in
  `roadmap/capstone.toml`.
- **The repositories**: a capstone spans one repository per layer, each named
  `capstone-<name>`, with the integration repository, `capstone-<slug>`, as the goal's root.
- **The remote** is under JaimeStill, outside the standards-lab organization:
  `https://github.com/JaimeStill/<repo>`.
- **The checkout** is `~/capstones/<repo>`, listed in `[workspace.paths]` in
  `.claude/marathon.toml`, outside `order` and the references catalog.
- **The coordinator**: a capstone's own `.claude/marathon.toml` names it under `[project]`, as
  `coordinator = "~/architecture/standards-lab"`.

The first is data-intelligence (`data-intelligence.md`): capstone-data-intelligence,
capstone-bunrei, and capstone-mikoshi.

Its services take names from Shinto practice: **Bunrei** processes, **Mikoshi** holds the
knowledge people work in, and **Kannushi** is the planned production harness service
(`ai-strategy.md`, layer 4). The existing system at `~/s2va/athena` keeps the name Athena.

A product the workspace configures keeps its own name: the model gateway is agentgateway. It was
called Torii until 2026-12-16, and finished tasks and findings keep that name.
