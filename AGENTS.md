# kotatsu

A C++23 async runtime with reflection-driven serialization, JSON-RPC and LSP,
and file system and process APIs. Library modules live under
`include/kotatsu/<module>/` (`async`, `cli`, `codec`, `fs`, `http`, `ipc`,
`meta`, `support`, `sys`, `zest`).

The detailed rules live in the skills under `.agents/skills/`; each skill's
description says when to load it. Load it at that moment — don't work from
memory.

## Hard Rules

- **Never skip, disable, or weaken a failing test** — no `continue-on-error`,
  no `skip = true` to hide breakage, no retries around flakiness. Fix the root
  cause. A failure on your branch is yours to fix now, even if it looks
  pre-existing (`main` is green), and never deferred to a follow-up PR.
- **Never push unverified code.** Run formatting and the local test suites
  before pushing ("it compiles" is not verified), and reproduce and fix
  failures locally rather than pushing guesses at CI.
- **Never rewrite history on an open PR branch** — no `--amend`, no force
  push, no rebase without asking first. Append ordinary commits; squash merge
  cleans up.
- **Never create or push tags, trigger release workflows, or publish
  anything** without explicit maintainer approval. Never change repository
  settings, rulesets, or branch protection.
- **Never merge without the maintainer's explicit authorization for that PR.**
  Approval of the plan or of another PR does not carry over. A PR that is
  green with every review thread handled is reported as ready, then left alone.

## Build systems

kotatsu has two builds: **CMake**, the primary one, and **Bazel**, the one
clice consumes.

- CMake's configuration lives in `CMakePresets.json`; trees land in
  `build/<preset>/`. Build with `pixi run build [preset]` (default `debug`;
  also `asan`, `tsan`, `no-exceptions`, ...) — this uses the pixi toolchain,
  never the system compiler.
- The main CI matrix is `cmake.yml` (all toolchains, sanitizers,
  no-exceptions/no-rtti variants, Linux on x86-64 and arm64), driving the
  same presets.
- Bazel (`MODULE.bazel`) is kept in step with CMake: a target per module in
  `BUILD.bazel`, the tests in `tests/BUILD.bazel`, the third-party libraries
  and the toolchain (xclang) from the clice Bazel registry, bazel.clice.io.
  `pixi run -e bazel bazel test //...` builds and tests it with xclang
  (`--config=no-exceptions`, `--config=no-rtti`, `--config=asan`, ... in
  `.bazelrc`); `bazel.yml` runs it in CI. A source, test or dependency added
  to CMake is added there too.

## Testing

- Tests live in `tests/<module>/`, split by level into `unit_tests`,
  `system_tests` and TypeScript integration tests (the `test-style` skill).
  `pixi run test [preset]` runs them all through ctest, which handles the
  snapshot dir and the drivers' paths. Running a test binary by hand — e.g. to
  pass `--test-filter` — must be done from the repo root with
  `--snapshot-dir=tests/snapshots`, or snapshot tests fail spuriously.
- Integration tests alone: `pixi run integration-test [preset]`
  (`ctest -L integration`).

## Documentation

`README.md` says what kotatsu is, with a line per module; `docs/README.md`
indexes the module pages and lists their dependencies; each `docs/<module>.md`
is a short overview (purpose, targets, one example, a line per header,
platform notes); `docs/building.md` has the target and option tables. The
headers' doc comments are the reference, which the pages link rather than
repeat. A change to a module's targets, options, dependencies, headers or the
names in its example updates those pages in the same PR.

## Skills

Read the relevant skill under `.agents/skills/` before acting: `cpp-style`
before writing C++, `test-style` before writing or moving tests,
`build`/`test` to build and run suites, `pr` before committing, opening,
watching or merging a PR, `resolve-comments` when handling PR review threads,
`format` (`pixi run format`) before every commit, and `codex` before
delegating work to the codex CLI (debugging, test writing, scoped
implementation; code reviews go to subagents).
