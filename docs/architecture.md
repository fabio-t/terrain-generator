# How it is built

## The core

`src/` holds one pipeline that every entry point calls through `TerrainBuilder` (`src/terrain.rs`).
The stages are `base.rs` (noise and land mask), `erosion.rs`, `breach.rs` and `hydrology.rs`, over
`grid.rs`, with `rng.rs` for the seeded draws and `render.rs` for images. The README's "Pipeline"
says what each stage does.

## Where an option lives

An option that changes generation has a home in each of these, and `AGENTS.md` rule 4 asks for all:

- `TerrainBuilder` and its parameter type: `src/terrain.rs`, checked in its validation.
- The CLI: `src/main.rs`.
- The GUI: `gui/src/main.rs`.
- The NIF: `native/terrain_generator_nif/src/lib.rs`, and `lib/terrain_generator.ex` for the
  Elixir options.
- The FFI: `native/terrain_generator_ffi/src/lib.rs` and `include/terrain_generator.h`, which
  fix the config struct's layout, and `java/com/github/fabioticconi/tergen/` (`TerrainConfig.java`,
  `TerrainGenerator.java`) on the Java side.
- The README's "What the options do", and the API doc of each language (`docs/rust_api.md`,
  `docs/elixir_api.md`, `docs/java_api.md`).
- `tests/determinism.rs`, when the option moves output.

Read `--breach-basins` (`breach_basins` in Rust) through each of these for a worked example.
