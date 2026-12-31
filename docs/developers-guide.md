# Developers' guide

## Spelling policy

Run the spelling gate with:

```bash
make spelling
```

`TYPOS_CONFIG_BUILDER_VERSION` in the `Makefile` pins the
`typos-config-builder` release the gate runs (currently `v0.1.3`). Raise it
together with the regenerated `typos.toml`, never on its own.

The tracked `typos.toml` is regenerated on every run from the live shared
dictionary and the repository-specific `typos.local.toml` overlay. Never edit
generated entries by hand; add only narrow repository terminology to the
overlay. Because the dictionary is live, `typos.toml` must never be drift
checked in continuous integration.

The focused shared config builder refreshes the dictionary into an untracked
local cache only when the authoritative copy is newer. A valid cache remains
usable when the network is unavailable. Quoted APIs and identifiers retain
their upstream spelling; put them in backticks or fenced code blocks where
practical rather than adding broad word-level exceptions.

## Build standard

Development builds follow the estate's Rust build standard, which
`.cargo/config.toml` sets and Cargo auto-discovers, so a bare `cargo build`
gets it. Every `rustflags` source enables the parallel `rustc` frontend with
`-Zthreads=8`, and the `cfg(target_os = "linux")` source also links with
`mold`; macOS and Windows keep their platform linker. `make build` for a
WebAssembly target (`CARGO_BUILD_TARGET` of `wasm32` or `wasm64`) takes LLVM,
because Cranelift has no WebAssembly target. A direct
`cargo build --target wasm32-unknown-unknown` takes LLVM by default, but an
opt-in or an inherited `CARGO_PROFILE_DEV_CODEGEN_BACKEND` can select
Cranelift; set `CARGO_UNSTABLE_CODEGEN_BACKEND=true` and
`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm` to be sure of LLVM. A Linux host
building for a Linux target links with `mold`, so install it before a `cargo`
build or a `make` development target, build scripts included; `make release`
and Make builds for a non-Linux target add no `mold`, though a caller's own
`RUSTFLAGS` may still name it. The estate standard is LLVM, the default codegen
backend; the Cranelift selection in `.cargo/config.toml` is commented out, with
review due 14 May 2027 (see the concordat decision record,
[adr-0004](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md)).
Uncommenting the selection is a persistent opt-in and must come with an update
to the contract in `tests/build_standard_backend.rs`. For a one-off opt-in, pass
`--config 'profile.dev.codegen-backend="cranelift"'`; Cranelift does not
unwind, so no test may rely on a caught panic under it. An inherited
`CARGO_PROFILE_*_CODEGEN_BACKEND` can still select it. The crate has no tests
of its own yet, so the suite is the build-standard contracts, and `make test`
passes `--all-targets --all-features`, which does not run doctests. Coverage is
on LLVM because `-Cinstrument-coverage` is LLVM-only and the test profile
inherits the development profile's backend.

The development profile also follows the dev-build footprint standard: it sets
`incremental = false` and `debug = 0`, and `.cargo/config.toml` sets the native
Cargo key `[unstable] embed-metadata = false`, which `nightly-2026-07-31` and
later pins use to keep metadata out of build artefacts. Do not replace it with
a raw `rustc` metadata flag; those broke build scripts.

Cargo applies a single `rustflags` source rather than merging them, and an
assigned `RUSTFLAGS` replaces every source. So each source repeats the frontend
flag, and the Makefile restates both flags as `STANDARD_RUSTFLAGS` for the
targets that assign `RUSTFLAGS`, adding them to any `RUSTFLAGS` the recipe
inherits (setup-rust exports one in CI) rather than replacing it; every `lint`
command assigns it too. The Makefile adds `mold` only when both the host and
the compilation target (`CARGO_BUILD_TARGET`, when set) are Linux; an Android
triple contains `-linux-` but is not Linux to Cargo's `target_os`, so it does
not get `mold`. `make release` assigns the inherited `RUSTFLAGS`, which is
empty when the caller exports none, so it takes neither flag. A bare
`cargo build --release` still takes both flags, because Cargo does not select
`rustflags` by profile. The target is read from `CARGO_BUILD_TARGET` alone,
which is the supported way to cross-compile here: a `--target` passed through
`TEST_FLAGS` or `CARGO_FLAGS` is invisible to Make, so set the variable as
well. CI installs `mold` before the first gate target.

`make lint` runs Whitaker on LLVM, because its Dylint driver builds outside
this workspace on a toolchain that need not carry the Cranelift component. The
recipe sets `CARGO_UNSTABLE_CODEGEN_BACKEND=true` (the driver crate is outside
the `[unstable]` table) and `CARGO_PROFILE_DEV_CODEGEN_BACKEND` from
`WHITAKER_CODEGEN_BACKEND`, which defaults to `llvm`. A failing Whitaker run
fails the target; a missing `whitaker` binary skips the check with a message.
The coverage step in `ci.yml` sets the same two variables for the same reason.

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold.

`tests/build_standard_contract.rs` (readers in
`tests/build_standard/support.rs`) holds the configuration and the Makefile
recipes to the flag rules. `tests/build_standard_backend.rs` holds the
Cranelift configuration and the coverage step's LLVM overrides, and includes
`tests/build_standard/lint_tests.rs`, which runs `make lint` against fake
`cargo` and `whitaker` programs (fixtures in `tests/build_standard/fakes.rs`)
to hold the Whitaker boundary and the rustdoc policy: `-D warnings` by default,
inherited flags kept, and a failing `cargo doc` stopping the target before
Clippy and Whitaker. No test builds a nested Cargo project, so whether rustdoc
rejects a given warning is rustdoc's behaviour and is not re-tested here.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, pinned in the `Makefile`. Both runs go through the
vendored `scripts/uv_gate.py` helper (`UV_GATE`), which needs `python3` 3.9 or
newer, finds `uv` on `PATH` (outside `~/.lody`) and runs offline first with at
most one online attempt; there is no `UV` override. `make all` and CI run the
target; `.github/cv005.toml` holds the repository name and nothing else. A
Dependabot pull request merged by the automerge workflow fires no push event,
so that merge publishes nothing until the next push to `main` or a manual
`workflow_dispatch` run (shared-actions #518 tracks the fix).

A `uv` that reports only `Git operation failed` for a Git source missing from
the cache is not retried online by the helper: warm the cache once by running
`uv tool run` on that source, or use a `uv` that names the offline reason.

`make lint` runs `make interrogate` first, which requires a docstring on every
definition under `INTERROGATE_TARGETS` (`scripts` and `tests` by default)
through the vendored helper. Add any new Python directory to the variable, and
run `make interrogate INTERROGATE_TARGETS="-vv scripts tests"` to list each
undocumented definition.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs cargo-mutants daily over what
changed, and over everything when started by hand, through the shared
`shared-actions` workflow. It is informational: a surviving mutant points at a
test gap and blocks nothing.
