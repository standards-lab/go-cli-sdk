# go-cli-sdk

go-cli-sdk is the command-line application SDK for Standards Lab's Go Elemental standard. It
provides a command dispatcher on the standard library's `flag` whose commands build only the
go-core graph nodes they declare, under go-core's lifecycle.

`github.com/standards-lab/go-cli-sdk` is a single Go module with two packages: `cli`, at its
root, and `scenario`, which runs a tool's narrated scenarios on it.

## Standard

`go-cli-sdk` is the command-line application SDK of
[Go Elemental](https://github.com/standards-lab/architecture/blob/main/standards/go-elemental/README.md), the
minimal-dependency Go standard. This README and each package's `doc.go` document the repository,
and [docs/dispatch.md](docs/dispatch.md) holds the reasoning behind the dispatcher's unexported
machinery.
It depends on the standard library and
[go-core](https://github.com/standards-lab/go-core) alone, a line `depguard` holds in the check.

`depguard` lists each allowed module twice, because an entry matches by prefix unless it ends in
`$`: once as the exact module path and once as a path under it, so a sibling module such as
`go-core-extra` is not allowed.

## Packages

- `cli` — a dispatcher of command trees on `flag`, with generated help, required and exclusive
  flags, input validation, and per-command composition: a command declares the graph nodes it
  needs, and `Program.Run` builds only those and runs the command under go-core's lifecycle,
  returning go-core's exit codes. A `Monitored` value's failure while a command runs is reported
  on one line naming its node, as in `prog watch: run: watched: connection lost`, and a scenario
  step's line names the step. `Command.Leaves` yields each leaf with the nodes a dispatch to
  it builds, so a composition root's layer test can build every leaf's set. Its `doc.go` lists
  every exported name.
- `scenario` — a runner of a tool's narrated scenarios, guided tours of its own commands, run as
  `<tool> scenario <name>` leaves. Each scenario builds only the graph nodes it declares, and a
  `Reporter` narrates its steps as plain text. A tool keeps its scenarios in its own package; its
  `doc.go` states how the tool mounts them and lists every exported name.

## Development

Tasks run through [mise](https://mise.jdx.dev):

```
mise run check      # build, vet, format, fix, tidy, test, and lint, then lint-context and lint-references; writes nothing
mise run currency   # report tools, Go, any toolchain line, direct and tool requirements, and action pins behind their latest, a held one with its reason; writes nothing
mise run upgrade    # move every trailing pin but a held one: tools, the go directive (removing any toolchain line), direct and tool requirements, and action pins
mise run fmt        # format all Go source
mise run tidy       # run go mod tidy
```

`mise run check` runs the step scripts in `scripts/check/`: `go.sh`, the Go gates, then `lints.sh`.
`mise run currency` and `mise run upgrade` run the shared `scripts/currency.sh`. Where
`MISE_ENV=agent` is set, as `.claude/settings.json` sets it for the agent, mise also loads the agent
profile, `mise.agent.toml`, which adds the tasks in `.agent/mise-tasks/`: `check:go` and
`check:lints`, one per step, and `test`, `vet`, and `lint`, one gate each.

Each package's tests sit in its `test/` directory as an external test package.

## License

[Apache License 2.0](LICENSE).
