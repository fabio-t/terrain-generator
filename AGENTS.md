# Terrain generator: the brief for agents

This file is for any coding agent or assistant working in this repository,
and for people who want the short version. It holds what you can't work out
from the code. What the project does is in [`README.md`](README.md), what
changed when in [`CHANGELOG.md`](CHANGELOG.md), and the rest in
[`docs/README.md`](docs/README.md).

## What this is

A deterministic procedural terrain generator in Rust. It produces a noise
heightmap, an island or archipelago mask, hydraulic erosion, optional basin
breaching, then hydrology: rivers, lakes and ocean. One core, five ways in:

| Entry point    | Where                         | Notes                                      |
|----------------|-------------------------------|--------------------------------------------|
| Rust library   | `src/` (`lib.rs`)             | Published to crates.io                     |
| CLI            | `src/main.rs`                 | `cli` feature, on by default               |
| Desktop GUI    | `gui/`                        | eframe app, its own workspace, not published |
| Elixir library | `lib/`, `native/terrain_generator_nif/` | Rustler NIF                       |
| Java library   | `java/`, `native/terrain_generator_ffi/` | C ABI + Foreign Function & Memory API |

Integration tests are in `tests/`, and Elixir tests in `test/`.

The GUI is a separate Cargo workspace with its own `gui/Cargo.lock`, so
the libraries never resolve eframe and the Hex package ships no GUI code.
Cargo commands run from the root do not reach it: use
`--manifest-path gui/Cargo.toml`, as `mise.toml`'s tasks do.

## Read before

| Before | Read |
|---|---|
| changing generated output, or `noise` | rule 1, `tests/determinism.rs`, README "Pipeline" and "Determinism and stored worlds" |
| adding or changing an option | rule 4, `docs/architecture.md`, README "What the options do" |
| changing a public API | `docs/rust_api.md`, `docs/elixir_api.md` or `docs/java_api.md` |
| `native/`, `include/` or any `unsafe` | `docs/java_api.md` "The C ABI directly", the `security` section of `.claude/roles.md` |
| the GUI | "What this is" above (its own workspace), `mise run gui` |
| moving a version or cutting a release | `docs/releasing.md` |
| bumping the toolchain or a dependency | rules 1 and 6, "CI" below |
| dispatching an agent | `.claude/HARNESS.md`, `.claude/roles.md` |

## Rules

1. **Generated terrain is a public contract.** Users store seeds, so the
   same seed and parameters must give the same map, on every platform and
   from every entry point. `tests/determinism.rs` holds golden checksums.
   If a change moves them, it is a breaking change. Make it on purpose:
   update the checksums, and call it out in the CHANGELOG with which layers
   move and for which options. Never update a checksum just to get green.
   `noise` generates part of the output, so it is pinned exactly
   (`=0.9.0`) and an upgrade is held to the same bar: move the pin by hand,
   run the goldens, and say so in the CHANGELOG.
2. **The libraries keep an MSRV**, because users build them from source on
   their own toolchain. `rust-version` in `Cargo.toml` is currently set by
   rustler. CI checks the libraries' workspace against it. Code in `src/`
   and `native/` must build on that version. The GUI is an app built with
   the pinned toolchain and is exempt.
3. **The library builds without its defaults**, so a library user pulls in
   only `noise`. `cli` (clap) and `png` are optional. CI builds
   `--no-default-features`, and `--features png` alone, so an import that
   only compiles with them on fails there.
4. **One option, every entry point**, so the generator is the same in every
   language (`docs/architecture.md` lists where an option goes). A
   generation option added to `TerrainBuilder` should reach the CLI, the
   GUI, the NIF and the FFI, plus the README's option section. If a PR
   leaves one out, it says so.
5. **Versions move together, at release time**, so one version names one
   output in every package. The version is in `Cargo.toml`, both
   `native/*/Cargo.toml`, `mix.exs`, and the jar name in `README.md` and
   `docs/java_api.md`. A feature PR bumps none of them.
6. **The lockfiles are committed** (`Cargo.lock`, `gui/Cargo.lock`,
   `mix.lock`) for a reproducible dependency graph, since `noise` is part of
   the output. CI builds with `--locked` (`mix deps.get --check-locked`).

## Checks

The toolchain is pinned in [`mise.toml`](mise.toml), and CI reads the same
line. With [mise](https://mise.jdx.dev):

```sh
mise install       # the pinned Rust, Erlang/OTP, Elixir and JDK
mise run ci        # fmt, clippy -D warnings, tests, the feature builds
mise run elixir    # if you touched lib/, test/ or the NIF
mise run java      # if you touched java/ or the FFI
```

Without mise, the commands are in `mise.toml`'s tasks. Run them with the
pinned version (`rustup toolchain install <version> -c clippy -c rustfmt`,
then `cargo +<version> ...`). A newer clippy can flag lints CI's doesn't
know yet, and an older one can miss lints CI enforces.

Green tests do not show the terrain looks right. If you changed generation,
render a map (`cargo run --release -- --help`, or `mise run gui`) and look
at it.

## CI

- **CI does not run on pull requests.** It runs on pushes to `main` and on
  demand (Actions → CI → Run workflow, on any branch). A maintainer
  dispatches it for outside PRs, so the local checks are the only feedback
  before review.
- **Only `main` saves the Actions cache.** Branches and tags restore
  `main`'s. The reasons are in the comments in `.github/workflows/ci.yml`.
  Keep them true if you edit the workflows.
- **Bumping the toolchain** is a one-line change to `mise.toml`. Run
  `mise run lint` on the new version first: new clippy lints fail CI under
  `-D warnings`, which is how CI broke on Rust 1.98.

## Merging

- **Pull requests are squash-merged, always**: one PR, one commit on `main`,
  never a merge commit or a rebase merge.
- **The PR description is the commit message.** The squash commit is built
  from the PR's title and description, so write it the way a commit says
  why, and keep it current as the PR changes.
- **`main`'s history is never rewritten.** No force-push to `main` without
  the maintainer's explicit go-ahead, whatever the reason.

## Releasing

A tag publishes for good: a version on crates.io or Hex can be yanked or
retired, never replaced, and users store seeds against it. So nothing is
tagged until the release PR, the one that moves the version (rule 5), has
had the four passes in [`docs/releasing.md`](docs/releasing.md). `release.yml`
makes the tag, since a cloud agent session cannot push one.

## Writing

- **Commit messages say why.** The subject says what the change is for. The
  body gives the reasoning, and the measurements behind it when there are
  any. Read `git log` for the house style. One concern per commit.
- **Comments explain why, not what.** They cover the decision, the
  trade-off, the number that justified it. When a comment is wrong it is a
  bug, so fix it in the same change.
- **CHANGELOG entries** go under `## Unreleased`, grouped by entry point,
  and are written for users, not for reviewers.
- **No em or en dashes in new text**, anywhere: use a hyphen with spaces or
  rewrite. Existing text keeps its dashes until it is touched.

## Agents

A Claude Code session that dispatches agents uses [`.claude/HARNESS.md`](.claude/HARNESS.md)
and [`.claude/roles.md`](.claude/roles.md). A change made through agents still
meets every rule above, and gets one adversarial review of the whole branch
before it merges, with a security pass when it touches a path the `security`
section of `roles.md` lists.

## Agent-specific files

This file is the brief for every tool; other tools' instruction files are
git-ignored. `CLAUDE.md` only imports it. `roles.md` cites these rules by
number and never restates one.
