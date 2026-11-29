# go-cli-sdk standards

The judgement calls the standards-reviewer applies to go-cli-sdk, beyond what `mise run check` enforces.

- A change that alters documented behavior updates the README and the affected `doc.go` in the same change.
- `architecture/standards/go-elemental/principles/dependencies.md`: the standard library and go-core only, across `go.mod` and every import.
- `architecture/standards/go-elemental/principles/tests-and-docs.md`: the doc.go inventory of `cli` and `scenario`.
- `architecture/standards/go-elemental/principles/release-and-ci.md`: the check, currency, and `v<semver>` tags cut from `CHANGELOG.md`.
- `architecture/standards/go-elemental/principles/cli-applications.md`: a command builds only the graph nodes it declares and runs them under go-core's lifecycle; `Program.Run`'s exit codes, with go-core's `ExitUsage` on a usage error and on requested help.
- `architecture/standards/go-elemental/principles/construction-and-execution.md`: `Program`, whose `Run` panics naming a nil `Root` or the missing one of `Graph` and `LifecycleConfig`; `cli.StringsValue`, the `flag.Value` a repeatable string flag is registered with through `fs.Var`.
- `architecture/principles/validation-first.md`: `Validate`, before a command's graph is built.
- `architecture/principles/context-architecture.md`: the README, `docs/`, and each `doc.go`.
- `architecture/principles/agent-separation.md`: the agent area in `.agent/`, the agent profile in `mise.agent.toml`, and `MISE_ENV=agent` in the Claude settings' `env`.
- `architecture/principles/comments.md`: every comment.
