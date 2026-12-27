# Mosaic

Mosaic is a pure-Tess **Vulkan 1.3 + Wasmtime + ECS** 2D/3D engine (Layer 3 on top of `tess/`, `grout/`, and `slate/`).

## Highlights

- **Pure-Tess Vulkan 1.3 Sub-Allocator (`src/gpu/alloc.tess`):** O(1) TLSF bitmap pools separated by linear vs. optimal resource granularity (`bufferImageGranularity`), dedicated large-block fallback, BDA flag chaining, persistent host mapping, and live allocator telemetry.
- **Bindless Vulkan 1.3 Renderer (`src/gpu/`, `src/render2d/`, `src/ui/`):** Dynamic rendering, Buffer Device Address (BDA), single global descriptor set for images/samplers, inline `shader [/attr/target .spirv64].` shaders, `/grout/gfx` backend with atomic shader hot-swap & rollback, single-draw-call instanced `Renderer2D`, and `/mosaic/ui` SDF UI rendering for Slate.
- **Unified Host & Guest Events (`src/events.tess`, `src/plugin/host.tess`):** Identical native and Wasm32 ergonomics across synchronous hierarchical cascades (`Ev/onWith`, `Ev/fireDown2`), world-level global handlers (`Ev/onGlobal`, `Ev/fireGlobal`), double-buffered cursor-tracked queued channels (`Ev/send`, `Ev/EventReader`), and automatic `EngineEvents` (`FrameBeginEvent`, `FrameEndEvent`, `WindowResizeEvent`, `KeyEvent`, `MouseButtonEvent`, `MouseScrollEvent`, `ModReloadedEvent`, `AssetReloadedEvent`).
- **Capability-Isolated Wasm32 & Native Mods (`src/plugin/host.tess`, `src/sdk/render.tess`):** `PluginHost` wraps `/grout/host/WasmHost` with Mosaic's `"mosaic.render"` 2D quad capability, orchestrated via `/grout/mod` and live-recompiled in-process via `/grout/host/EmbedCompiler` + `/grout/reload/GuestReloader`.
- **Pure-Tess Image, Mipmap & Codec Pipeline (`src/image.tess`):** `MosaicImage` wraps `/grout/image` (BMP, PNG, JPEG, KTX2, user-defined `CodecRegistry`, linear-premultiplied CPU mipmaps) with direct multi-mip Vulkan 1.3 bindless texture uploads (`uploadImage`, `uploadMipSlice`, `PluginHost.attachImages`).
- **Vulkan 1.3 BDA glTF 2.0 3D & GPU Skinning Renderer (`src/gltf.tess`, `src/gltf/`):** `MosaicGltf` and `GltfRenderer` wrap `/grout/gltf` with static `DEVICE_LOCAL` BDA mega-buffers (vertices, skin weights, indices, PBR materials), bindless mipmapped textures, per-frame persistently mapped BDA rings (`frame_ring`, `draw_ring`, `joint_ring`), hardware 4-bone `.spirv64` GPU skinning, `D32_SFLOAT` depth-buffered dynamic rendering, `OrbitCamera`, and `PluginHost.attachGltfs`.
- **Declarative `.asset.tess` / `.tesspack` & Native `.so` Passes:** Zero-copy typed assets (`/grout/asset`, `AssetReloader`) and `--emit=sharedlib` custom render passes (`HotRenderPass` / `NativeReloader`) with `export_state` → `on_reload` state handoff.

## Documentation

- **[Mosaic Developer Guide](https://mosaic-engine.dev/guide/)** ([source](../docs/mosaic/guide.md))
- **[Architecture & Pure-Tess Vulkan Allocator](https://mosaic-engine.dev/architecture/)** ([source](../docs/mosaic/architecture.md))
- **[Bindless Renderer & Shaders](https://mosaic-engine.dev/renderer/)** ([source](../docs/mosaic/renderer.md))
- **[Plugin & Event Specification](https://mosaic-engine.dev/plugins/)** ([source](../docs/mosaic/plugins-and-events.md))
- **[Mosaic API Reference](https://mosaic-engine.dev/api/)** ([source](../docs/mosaic/api/index.md))

## Quick Start

All commands below assume you are inside `mosaic/` with sibling `../tess`, `../base`, and `../grout` checkouts and `tess` installed via `tessup`:

```sh
# List all build steps
tess build --list-steps

# Run the full engine + sandbox test suite (Vulkan validation enabled)
tess build test

# Build & run the minimal single-file Vulkan bindless demo
tess build run-demo

# Build & run the interactive Vulkan 1.3 + Slate UI image & mipmap studio demo
tess build run-image-demo

# Build & run the interactive Vulkan 1.3 BDA glTF 2.0 viewer (greenman.glb + animation selector + orbit camera)
tess build run-gltf-demo

# Build & run the interactive 2D dungeon sandbox (Wasm32 hot-reload + .so HUD overlay)
tess build run-sandbox
```

Pass CLI flags to an example after `--`:

```sh
# Run the exact same 3 mod files compiled natively instead of Wasm32
tess build run-sandbox -- --native

# Disable the native .so HUD overlay pass or live file watching
tess build run-sandbox -- --no-overlay
tess build run-sandbox -- --no-watch
```

Set `MOSAIC_VALIDATION=1` to enable Vulkan validation layers during interactive runs.

## Repository Layout

```text
mosaic/
├── package.tess                  # Mosaic engine library manifest
├── build.tess                    # Build DAG (deps, shaders, assets, plugins, test, demo, sandbox)
├── src/                          # Engine modules (no game-specific code)
│   ├── api.tess, audio.tess, client.tess, events.tess, frame.tess, gltf.tess, image.tess, ui.tess, window.tess, lib.tess
│   ├── gltf/                     # Vulkan 1.3 BDA glTF 2.0 mega-buffer uploader, GPU skinning shader, OrbitCamera & GltfRenderer
│   ├── gpu.tess, gpu/            # Pure-Tess TLSF Vulkan allocator, bindless layer & /grout/gfx backend
│   ├── plugin/                   # PluginHost wrapping /grout/host/WasmHost with "mosaic.render" & EngineEvents
│   ├── render2d.tess, render2d/  # Renderer2D, Camera2D, SpriteAtlas, HotRenderPass, inline shader
│   ├── ui/                       # Single-draw-call bindless Vulkan 1.3 SDF renderer for /slate/*
│   └── sdk/                      # Mosaic 2D Render ABI effect ("mosaic.render") + RenderQueue
├── test/                         # Engine unit & integration tests + test fixtures (package.tess)
└── examples/
    ├── demo.tess                 # Minimal single-file Vulkan 1.3 bindless + inline SPIR-V demo
    ├── gltf_demo.tess            # Interactive Vulkan 1.3 BDA glTF 2.0 viewer (greenman.glb, animation selector, orbit camera)
    ├── image_demo.tess           # Interactive Vulkan 1.3 + Slate UI image/mipmap/KTX2/custom-codec studio
    └── sandbox/                  # Self-contained 2D dungeon sandbox package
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
