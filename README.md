# Mosaic

Mosaic is a Vulkan 1.3 + Wasmtime + ECS 2D/3D engine written in Tess (Layer 3 on top of `tess/` and `grout/`).

## Highlights

- **Bindless Vulkan 1.3 + VMA** (`src/gpu/`, `src/render2d/`): dynamic rendering, buffer device address (BDA), single descriptor set for images/samplers, inline `shader [/attr/target .spirv64].` shaders, and a `/grout/gfx` backend with atomic shader hot-swap & rollback.
- **Multi-World Archetypal ECS** (`/grout/ecs`): zero-copy shared `'Ecs` linear memory across the native host and sandboxed Wasm32 mods, relational event cascades, singleton `Resource`s, and `/refl` live schema migration.
- **Capability-Isolated Wasm32 & Native Mods** (`src/plugin/host.tess`, `src/sdk/render.tess`): Layer 3 `PluginHost` wraps Layer 2 `/grout/host/WasmHost` and attaches Mosaic's `"mosaic.render"` 2D quad capability, while mods import portable `/grout/ecs`, `/grout/app`, and `/grout/window` effects compiled directly to both Wasm32 and native with zero manual wrapper boilerplate, orchestrated via `/grout/mod` and live-recompiled in-process via `/grout/host/EmbedCompiler` + `/grout/reload/GuestReloader`.
- **Declarative `.asset.tess` / `.tesspack`** (`/grout/asset`, `/grout/reload/AssetReloader`): zero-copy typed config and sprite-atlas assets with live in-process hot-reload.
- **Hot-Reloadable Native `.so` Render Passes** (`src/render2d/hot_pass.tess`): `--emit=sharedlib` passes loaded via `/grout/reload/NativeReloader` with `export_state` → `on_reload` state handoff and compile-error rollback.

## Quick Start

All commands below assume you are inside `mosaic/` with sibling `../tess` and `../grout` checkouts and `tess` installed via `tessup`:

```sh
# List all build steps
tess build --list-steps

# Run the full engine + sandbox test suite (Vulkan validation enabled)
tess build test

# Build & run the minimal single-file Vulkan bindless demo
tess build run-demo

# Build & run the interactive 2D dungeon sandbox (Wasm32 hot-reload + .so HUD overlay)
tess build run-sandbox
```

Pass CLI flags to an example after `--`:

```sh
# Run the sandbox with the exact same 3 mod files compiled natively instead of Wasm32
tess build run-sandbox -- --native

# Disable the native .so HUD overlay pass or live file watching
tess build run-sandbox -- --no-overlay
tess build run-sandbox -- --no-watch
```

Set `MOSAIC_VALIDATION=1` to enable Vulkan validation layers during interactive runs.

## Repository Layout

```text
mosaic/
├── package.tess                  # Pure Mosaic engine library manifest
├── build.tess                    # Build DAG (deps, shaders, assets, plugins, test, demo, sandbox)
├── src/                          # Engine modules (no game-specific code)
│   ├── api.tess, client.tess, frame.tess, window.tess, lib.tess
│   ├── gpu/                      # Vulkan 1.3 + VMA bindless layer & /grout/gfx backend
│   ├── plugin/                   # PluginHost wrapping /grout/host/WasmHost with "mosaic.render"
│   ├── render2d/                 # Renderer2D, Camera2D, SpriteAtlas, HotRenderPass, inline shader
│   └── sdk/                      # Mosaic 2D Render ABI effect ("mosaic.render") + RenderQueue
├── test/                         # Engine unit & integration tests + test fixtures (suite.tess)
└── examples/
    ├── demo.tess                 # Minimal single-file Vulkan 1.3 bindless + inline SPIR-V demo
    └── sandbox/                  # Self-contained 2D dungeon sandbox package
        ├── package.tess          # Depends on mosaic, grout, tess
        ├── main.tess             # Host binary (no Vulkan/GLFW/Wasmtime FFI imports)
        ├── types.tess            # Shared portable ECS components, events, relations, config schema
        ├── atlas_gen.tess        # Procedural 128x128 roguelike pixel-art tileset generator
        ├── overlay_pass.tess     # Standalone --emit=sharedlib native .so HUD overlay pass
        ├── assets/
        │   ├── sandbox_config.asset.tess   # Window title, size, and camera zoom
        │   └── sandbox_atlas.asset.tess    # Declarative 16-sprite atlas manifest
        ├── mods/
        │   ├── gameplay/         # Input, movement, projectiles, particles, enemy AI
        │   ├── behavior/         # Armor/status/tile event cascades + Hook Chain
        │   └── render/           # Camera tracking, tile/sprite batching, phase aura, HP bars
        └── test/                 # Sandbox Wasm-vs-native parity & hot-reload tests
```

## Sandbox Controls

| Key | Action |
|---|---|
| `WASD` / Arrows / `HJKL` | Move hero & bump-attack adjacent enemies |
| `Space` | Fire an arcane bolt projectile |
| `1` | Toggle **PhaseShift** (damage immunity, phase through cracked walls, rotating aura) |
| `2` | Toggle **Burning** (ember tint + amplified damage) |
| `3` | Spawn a goblin + spark burst |
| `R` | Restore hero HP |
| `Tab` | Show / hide the native `.so` HUD overlay pass |
| `Escape` | Quit cleanly |

## Try Live Hot-Reloading

Launch the sandbox (`tess build run-sandbox`) and leave the window open while editing and saving any of these files:

1. **Live declarative asset reload** — open [sandbox_config.asset.tess](examples/sandbox/assets/sandbox_config.asset.tess), change `.title` (e.g. `"My Dungeon"`) or `.camera_zoom` (e.g. `1.5`), and save. Mosaic recompiles `sandbox.tesspack` in-process and updates the window title, size, and camera zoom immediately.
2. **Live Wasm32 mod reload (world state intact)** — press `1` in the sandbox to enable PhaseShift (cyan aura). Open [mods/behavior/main.tess](examples/sandbox/mods/behavior/main.tess), change `registerV1 ()` inside `mod_wire` to `registerV2 ()`, and save. The hero's aura switches to violet-gold immediately without resetting the dungeon. You can also live-edit [mods/gameplay/main.tess](examples/sandbox/mods/gameplay/main.tess) and [mods/render/main.tess](examples/sandbox/mods/render/main.tess).
3. **Live native `.so` render pass reload (state preserved)** — open [overlay_pass.tess](examples/sandbox/overlay_pass.tess), change `accent_r` / `accent_g` / `accent_b` (e.g. to warm amber `0.98, 0.55, 0.15`), and save. The top-left HUD pill recompiles to a new versioned `.so` and swaps colors while its animated tick bar (`overlay_ticks`) continues uninterrupted via `export_state` → `on_reload`.
