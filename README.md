# atto-run.rs

Initial component extraction candidate. The CLI entrypoint is the exact existing public launcher wrapper from commit 4be4ea28a1bd88c07877a15c84b908f402455dce, retaining the MIT license. The root virtual workspace contains the standalone CLI crate. It delegates to the same implementation through an immutable public Git dependency; it is not yet an independent domain engine. Do not make the launcher depend on this component while it still depends on the launcher: that would introduce a dependency cycle.

Scope remains the existing explicitly permissioned run adapter; no new backend or execution capability is claimed. The dependency lock is not yet resolved, and direct vs launcher-mediated real operation parity is pending. The descriptor is metadata only, not release catalog admission.

Run `cargo build` and `cargo test` to qualify the candidate and commit a Cargo-resolved lock before release. No source code was copied from private repositories.

## CLI command and option reference

Canonical launcher: `atto run FILE [OPTIONS]`. This candidate uses the same pinned parser with binary spelling `atto-run`. Required source path; optional `--compiler PROGRAM` and repeatable `--compiler-arg ARG`; policy options cannot be passed through raw compiler arguments.

- Profiles: mutually exclusive `--release`, `--strict-aot`, `--hard-rt`; independent `--freestanding`.
- Permissions: `--permission-check=runtime|compile` (runtime default), `--allow-all`, `--no-prompt`; scoped allow and deny pairs for read/write/net/env/run/sys/ffi/import. Bare flag means entire category; use equals for a scoped list. Denies override allows in the intended contract; backend enforcement needs separate qualification.
- `-h/--help` and `-V/--version` come from clap.

The pinned backend parser blob is 68044ed1a42385985bc83f52fd98b6a2d11ce723. Scheduler history includes `--scheduler-mode`, `--scheduler-threads`, `--scheduler-quantum`, `--scheduler-queue-bound`, `--scheduler-seed`, `--scheduler-backlog`, `--scheduler-max-catch-up`, `--clock-mode`, `--time-scale`, `--deadline-miss`; these are not accepted first-class run flags in the pinned parser and raw compiler-arg rejects them. See [central recovery #6](https://github.com/atto-lang/atto-cli-spec.md/pull/6). This documentation adds no implementation or test pass claim.

### Specification and qualification

Candidate v1 sources: [commands](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/commands-v1.md), [dispatch](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/dispatch-v1.md), [manifest/distribution](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/cli-manifest-v1.md), [Rust repository layout](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/repository-layout-v1.md), [conformance](https://github.com/atto-lang/atto-cli-spec.md/blob/35de2dfed406db2ad4b74a78ce99ae7b6ff81362/spec/conformance-v1.md). These are contract requirements, not release evidence. The component owns its parser; generic launcher forwarding preserves native arguments and structured stdout. Managed installation requires a reviewed exact-version catalog, verified artifacts and qualified direct/launcher operation tests; layout/help alone is not qualification. Record unsupported and not-executed cases explicitly.
