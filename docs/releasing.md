# Releasing

A tag publishes for good: a version on crates.io or Hex can be yanked or
retired, never replaced, and users store seeds against it. So nothing is
tagged until the release PR, the one that moves the version (`AGENTS.md` rule 5), has
had four passes, and its description records what each found:

1. **Dependencies.** Everything is on its latest release, or the PR says
   why not: the Cargo lockfiles (`cargo update --dry-run --verbose` lists
   what is held back), `mix.lock` (`mix hex.outdated`), the GitHub
   Actions, the pinned runtimes in `mise.toml`. The libraries still build
   on the MSRV.
2. **Security.** No known advisory in the Cargo lockfiles (`cargo
   audit`), and no retired Hex package (`mix hex.audit`). The `unsafe`
   code in `native/` is re-read: every pointer, length and size crossing
   the C ABI and the NIF is checked before use. Workflow permissions are
   the least each job needs, and no secret reaches a job that does not
   publish.
3. **Performance.** Generation is timed against the previous release, on
   the same machine, for the README's example maps (`cargo run --release`
   on both tags). A slowdown is explained in the PR, or fixed.
4. **Documentation.** The README, `docs/`, the rustdoc
   (`RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`) and the Elixir docs
   (`mix docs`) match the code. Every option is documented (`AGENTS.md` rule 4). The
   CHANGELOG section reads as release notes, since it becomes them. The
   packages ship what they should (`cargo package --list`,
   `mix hex.build --unpack`).

Before the tag, the `adversary` and `security` agents also review everything
since the last tag (`.claude/HARNESS.md`, "Triggers"), if the release is made
through agents.

Then the release PR is squash-merged, and `release.yml` is run on `main`
with `cut` (Actions → Release → Run workflow). It checks that the
manifests agree and the CHANGELOG names the version, builds and tests the
CLI and the native libraries for every platform, and only then tags that
commit (`v1.2.3`, annotated) and publishes the GitHub release, with that
version's CHANGELOG section as the notes. After that it publishes to
crates.io (trusted publishing) and Hex (the `HEX_API_KEY` secret). A
cloud agent session cannot push tags, which is why the workflow makes
the tag. A hand-pushed tag releases the same way, and is how a
pre-release (`v1.2.3-rc1`) is made; it stops at the GitHub release. If a
release fails after its tag exists, run `release.yml` on the tag to
finish it: every step skips what is already published.
