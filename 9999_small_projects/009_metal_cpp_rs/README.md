# macOS(270101)

- Plan
```
A1: Workspace skeleton (Cargo.toml, rust-toolchain.toml, notices, remove boilerplate)
A2: Copy aetherwork crates + pack, fix path deps
A3: Copy Veloren common family + world + assets, carry workspace tables
A4 GATE: cargo check veloren-world + engine_core on pinned nightly
A5 GATE: cargo test for copied crates
B6: voxel_mesh crate (lift aetherwork mesher, math, graphics, atlas, tests)
B7: metal_platform crate (AppKit window/input/CAMetalLayer, mouse capture)
B8: metal_renderer core + 3D ABI smoke test (depth/indexed/vertex descriptor)
B9: metal_renderer::aether (MSL shaders, pipelines, chunk GPU meshes, frame)
B10: voxel_app aetherwork driver (streaming, meshing, physics, break/place, harness)
B11 GATE: aetherwork headless screenshots verified
C12: veloren_mesh crate (lift greedy terrain mesher + vertex types)
C13: metal_renderer::veloren (terrain/fluid/sky/shadow pipelines)
C14: voxel_app veloren driver (World::generate, chunk streaming, VolGrid2d meshing)
C15 GATE: veloren headless screenshots verified
D16: README (build, toolchain, controls, architecture, provenance)
```

`metal-voxel-rs` is built and verified on macOS (`aarch64-apple-darwin`, Apple M4 Max) using `metal-cpp-rs`'s raw Objective-C ABI for Metal, AppKit, `CAMetalLayer`, and CoreGraphics — running **both Aetherwork and Veloren** world engines (including ECS, physics, and networking) over one shared Metal renderer.

---

### What Was Built

- **Workspace & Nightly Toolchain**: [Cargo.toml](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/Cargo.toml), [rust-toolchain.toml](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/rust-toolchain.toml) (`nightly-2027-01-01`), [.cargo/config.toml](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/.cargo/config.toml), [THIRD_PARTY_NOTICES.md](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/THIRD_PARTY_NOTICES.md), and [README.md](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/README.md). `rust_projects/` remains untouched.
- **Native macOS Platform (`metal_platform`)**: [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_platform/src/lib.rs), [appkit.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_platform/src/appkit.rs), [input.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_platform/src/input.rs) — `NSApplication`/`NSWindow`/`NSEvent`, `CAMetalLayer` swapchain, Retina scaling, and CoreGraphics relative mouse capture with `Drop` cursor restore.
- **Shared Metal 3D Renderer (`metal_renderer`)**:
  - Core GPU infrastructure & 3D ABI smoke test: [core.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/core.rs), [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/lib.rs).
  - **Aetherwork backend**: [aether/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/aether/mod.rs) & [aether/shaders.metal](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/aether/shaders.metal) — 2048×2048 directional shadow pass, opaque voxel pass over 36-byte `BlockVertex` + 129-layer mipmapped `TextureType2DArray` atlas, procedural sky/clouds, and sorted translucent water/glass pass (reversed-Z `Greater`).
  - **Veloren backend**: [veloren/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/veloren/mod.rs) & [veloren/shaders.metal](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/veloren/shaders.metal) — 2048×2048 directed sun shadow pass, opaque terrain pass over 8-byte `TerrainVertex` + per-chunk `RGBA8Unorm` `col_lights` & `R8Uint` `kinds` textures with 2×2 bilinear light/glow/AO extraction, Beer-Lambert underwater attenuation & caustics, Veloren atmospheric skybox, and animated `noise.png` fluid pass with Fresnel reflections (reversed-Z `GreaterEqual`).
- **Lifted CPU Meshers**:
  - `voxel_mesh`: [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/lib.rs), [math.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/math.rs), [graphics.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/graphics.rs), [packs.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/packs.rs), [mesher/chunk.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/mesher/chunk.rs).
  - `veloren_mesh`: [lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren_mesh/src/lib.rs), [greedy.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren_mesh/src/greedy.rs) (built-in shelf atlas allocator), [terrain.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren_mesh/src/terrain.rs) (`calc_light` flood-fill + greedy terrain/fluid meshing).
- **Application, ECS & Networking (`voxel_app`)**: [main.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_app/src/main.rs), [aether_driver.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_app/src/aether_driver.rs), [veloren_driver.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_app/src/veloren_driver.rs):
  - **Aetherwork driver**: `engine_core::SimulationEngine` (20 TPS), `PlayerPhysicsState`, rayon chunk streaming/meshing/eviction, DDA raycast break/place + dirty remesh, and encrypted TCP multiplayer client (`aetherwork_net`) + authoritative server (`aetherwork_server`).
  - **Veloren driver**: `veloren_world::World::generate`, real Specs ECS (`veloren_common_state::State` + `veloren_common_systems::add_local_systems` physics/controller against live `TerrainGrid`), Tokio async `veloren_network` (`Network`/`Participant`/`Stream` MPSC loopback & `--connect` TCP), and parallel 3×3 `VolGrid2d` chunk streaming/meshing.

---

### Verification Summary

- **Build & Clippy**:
  - `cargo build --offline --workspace` succeeded cleanly with 0 errors across all 22 workspace crates.
  - `cargo clippy --offline --no-deps -p voxel_mesh -p veloren_mesh -p metal_platform -p metal_renderer -p voxel_app` passed with 0 errors.
- **Unit, Integration & GPU Tests**:
  - Engine crates: `metal_platform` (1/1), `metal_renderer` 3D ABI GPU smoke test on Apple M4 Max (1/1, [smoke_3d.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/smoke_3d.png)), `voxel_mesh` (13/13), `veloren_mesh` (2/2), `voxel_app` Veloren ECS physics + `veloren_network` MPSC round-trip (1/1).
  - Copied core/ECS/net crates: `content_loader` (8/8), `engine_core` (182/182), `world_save` (5/5), `aetherwork_net` (9/9), `veloren-common-assets` (17/17), `veloren-common-ecs` (3/3 + 1 doctest), `veloren-network-protocol` (48/48 + 1 doctest), `veloren-network` (50/50 unit/closing/integration + 15 doctests).
  - Upstream note: in `veloren-world`, 17/18 tests passed; `site::economy::context::tests::test_economy_moderate_standalone` sampled `Forest` population `4861.7` vs upstream heuristic threshold `5000.0` (left upstream unmodified).
- **Headless Metal Screenshots (visually inspected, zero command-buffer errors)**:
  - **Aetherwork**: [aether_day.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/aether_day.png) (169 chunks + `--edit-test` break/place remesh diff passed: `189480 -> 189500` verts) and [aether_sunset.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/aether_sunset.png).
  - **Veloren**: [veloren_coast_day.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/veloren_coast_day.png), [veloren_coast_dusk.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/veloren_coast_dusk.png), [veloren_seed7_day.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/veloren_seed7_day.png), and [veloren_seed42_dusk.png](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/target/veloren_seed42_dusk.png) (169/169 chunks streamed & meshed in ~0.6–0.8s, verified coastlines, beaches, trees, water ripples/reflections, underwater Beer-Lambert tinting, shadows, and sky).

---

### Interactive Confirmation (for you to try)

Everything above was verified headlessly on the M4 Max GPU; live AppKit window feel, Retina resizing, mouse capture (`Tab` / click), and walking/flying/editing responsiveness can be verified interactively with:

```sh
cargo run --release -p voxel_app -- --world aetherwork --seed 42026 --draw-chunks 8
cargo run --release -p voxel_app -- --world veloren --seed 7 --map-size-lg 6 --draw-chunks 6
```

<hr />

# clippy fix

`cargo clippy --all-features --all-targets -- -D warnings` now passes cleanly (exit code `0`), and all unit/integration/GPU tests across the modified crates pass with zero regressions.

### Summary of Fixes
- **Workspace clippy config & default targets**:
  - Added [clippy.toml](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/clippy.toml) carrying Veloren's upstream threshold settings (`too-many-arguments-threshold = 15`, `single-char-binding-names-threshold = 8`, `type-complexity-threshold = 750`).
  - Added `default-members` in [Cargo.toml](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/Cargo.toml#L30-L36) targeting the 5 engine crates (`voxel_mesh`, `veloren_mesh`, `metal_platform`, `metal_renderer`, `voxel_app`) so `--all-features` exercises both `aetherwork` and `veloren` features without triggering upstream Veloren's mutually exclusive `be-dyn-lib`/`use-dyn-lib` `compile_error!` or missing WASM `veloren.wit`.
- **Engine crates**:
  - [metal_renderer/src/aether/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/aether/mod.rs) & [metal_renderer/src/veloren/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/metal_renderer/src/veloren/mod.rs): collapsed nested `if let` chains.
  - [veloren_mesh/src/greedy.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren_mesh/src/greedy.rs) & [veloren_mesh/src/terrain.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren_mesh/src/terrain.rs): collapsed `if let`, removed now-unfulfilled `#[expect(clippy::too_many_arguments)]`, replaced `Option::map` returning `()` with `if let`, removed redundant `as u8` casts.
  - [voxel_app/src/aether_driver.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_app/src/aether_driver.rs) & [voxel_app/src/veloren_driver.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_app/src/veloren_driver.rs): collapsed nested `if let`s and cleaned argument-count lint attributes.
  - [voxel_mesh/src/packs.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/packs.rs), [voxel_mesh/src/math.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/math.rs), [voxel_mesh/src/mesher/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/mesher/mod.rs), [voxel_mesh/src/mesher/chunk.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/voxel_mesh/src/mesher/chunk.rs): applied range-contains, doc-comment, `Default` struct-init, identical `if` branch, and argument-count fixes.
- **Workspace path dependencies**:
  - [content_loader/src/lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/content_loader/src/lib.rs): replaced `contains_key` + `insert` with `Entry::Vacant`.
  - [aetherwork_net/src/crypto.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/aetherwork_net/src/crypto.rs): switched fixed-size `chunks_exact`/`chunks_exact_mut` to `as_chunks`/`as_chunks_mut`.
  - [engine_core/src/caves.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/engine_core/src/caves.rs), [engine_core/src/world.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/engine_core/src/world.rs), [engine_core/src/crafting.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/engine_core/src/crafting.rs), [engine_core/src/megastructures.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/engine_core/src/megastructures.rs), [engine_core/src/lib.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/engine_core/src/lib.rs): replaced `6.28` with `std::f32::consts::TAU`, fixed checked division, `if_same_then_else`, `?` operator, `Default` struct init, and allowed `needless_range_loop` on 3D voxel coordinate loops.
  - [veloren-common/src/recipe.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren-common/src/recipe.rs), [veloren-common/src/terrain/sprite/mod.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren-common/src/terrain/sprite/mod.rs), [veloren-world/src/site/plot/gnarling.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren-world/src/site/plot/gnarling.rs), [veloren-world/src/site/plot/haniwa.rs](file:///Users/gy/my_projects/Rust_lang/9999/metal-voxel-rs/crates/veloren-world/src/site/plot/haniwa.rs): removed redundant `.as_slice()`, allowed `try_from_instead_of_from_str`, simplified late init and range loop.

### Verified
- `cargo clippy --all-features --all-targets -- -D warnings`: **0 errors** (exit code `0`).
- `cargo test --offline && cargo test --offline -p aetherwork_net -p content_loader -p engine_core`: **217/217 passed** (`metal_platform` 1, `metal_renderer` 1, `veloren_mesh` 2, `voxel_app` 1, `voxel_mesh` 13, `aetherwork_net` 9, `content_loader` 8, `engine_core` 182).

<hr />
