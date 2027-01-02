# 270102
I created the `HELL KOREA` game homepage on top of `metal-voxel-rs`'s default Aetherwork 3D screen, with **Apple SD Gothic Neo** typography and grounded walk-only physics (no fly mode).

### What Was Built

- **Workspace dependencies ([Cargo.toml](file:///Users/gy/my_projects/Rust_lang/9999/game_hell_korea/Cargo.toml))**: Replaced the non-existent root package dependency `metal-voxel-rs` with the actual member library crates from `metal-voxel-rs` at `rev = "cc8d9e4"` (`metal_platform`, `metal_renderer` with `aetherwork` feature, `voxel_mesh`, `engine_core`, `content_loader`), plus `metal-cpp-rs` and `ab_glyph` for typography.
- **Grounded Default 3D World ([world.rs](file:///Users/gy/my_projects/Rust_lang/9999/game_hell_korea/src/world.rs))**:
  - Runs the default `metal-voxel-rs` Aetherwork 3D screen (`seed = 42026`, `AetherToon` preset, `day_phase = 0.22`, `draw_chunks = 6`, 4-pass Metal shadow/opaque/sky/water rendering).
  - Spawns the player directly on solid natural ground overlooking an open panoramic vista (never floating midair or inside trees).
  - Locks `PlayerPhysicsState` strictly to `GameMode::Survival` (`flying = false`) — no `--fly` flag, no `F` flight toggle, and no creative flight controls.
- **Metal 2D UI & Apple SD Gothic Neo Renderer ([ui.rs](file:///Users/gy/my_projects/Rust_lang/9999/game_hell_korea/src/ui.rs))**:
  - Loads macOS's `/System/Library/Fonts/AppleSDGothicNeo.ttc` directly across 5 weights (`Regular`, `Medium`, `SemiBold`, `Bold`, `Heavy`) using an on-demand shelf-packed GPU glyph atlas supporting both Latin and Hangul Unicode glyphs at native Retina DPI.
  - Encodes crisp SDF rounded panels, gradients, borders, drop shadows, and text directly onto `metal_renderer`'s target texture in a `LoadActionLoad` pass.
- **Homepage, Settings, Pause & Game Loop ([homepage.rs](file:///Users/gy/my_projects/Rust_lang/9999/game_hell_korea/src/homepage.rs), [main.rs](file:///Users/gy/my_projects/Rust_lang/9999/game_hell_korea/src/main.rs))**:
  - **Homepage**: Live 3D grounded voxel world background with `START GAME`, `SETTINGS`, `NEW WORLD SEED`, and `QUIT` (mouse hover/click and `W/S`/`↑/↓` + `Enter`), live world status pill, and quick `T` (time of day) / `G` (graphics preset) preview keys.
  - **Settings**: Live-previewing controls for Graphics Preset, Time of Day, Draw Distance, and World Seed, plus grounded survival control reference.
  - **Playing & Pause**: Minimal crosshair, 3-slot block hotbar (`1`–`3` Brass / Slate / Timber), left-click break / right-click place, `WASD` + `Shift` + `Space` grounded movement, and `Esc` / `P` pause overlay with `RESUME GAME`, `SETTINGS`, `RETURN TO HOMEPAGE`, and `QUIT`.

### Verification

- `cargo test --offline`: 3/3 tests passed (including `AppleSDGothicNeo.ttc` loading all 5 weights and rasterizing Latin & Hangul glyphs, and survival no-fly physics enforcement).
- `cargo clippy --offline --no-deps` and `cargo fmt`: passed with zero warnings.
- Rendered and visually inspected offscreen 1280×720 Metal GPU screenshots on Apple M4 Max for `home`, `settings`, `play`, and `paused` screens.

### Run the Game

```sh
cargo run --release
```

*(You can also preview a specific screen or capture an offscreen screenshot via e.g. `cargo run -- --screen home --shot target/home.png`.)*
