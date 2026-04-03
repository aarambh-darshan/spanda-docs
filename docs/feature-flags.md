# Feature Flags

Complete reference for all spanda Cargo feature flags. Each flag controls what functionality is compiled into your binary.

## Summary Table

| Flag | Default | Dependencies Added | Description |
|------|---------|-------------------|-------------|
| `std` | Yes | None | Wall-clock driver, `AnimationDriver`, thread-safe internals, callbacks |
| `wasm` | No | `wasm-bindgen`, `web-sys`, `js-sys` | `RafDriver`, `start_raf_loop` for browser animation loops |
| `wasm-dom` | No | `web-sys` (extended features) | DOM plugins: FLIP, SplitText, ScrollSmoother, Draggable, Observer |
| `palette` | No | `palette` | Colour-space interpolation (Lab, Oklch, linear sRGB) and direct `Interpolate` impls |
| `bevy` | No | `bevy` | `SpandaPlugin`, component derives, ECS systems |
| `split_text` | No | None | `SplitText` utility for character/word/line text splitting |
| `serde` | No | `serde` | `Serialize` / `Deserialize` on all public types |
| `tokio` | No | `tokio` | `async` / `.await` support for timeline completion |
| `gpu` | No | `wgpu`, `pollster`, `bytemuck` | Hardware-accelerated GPU compute shader batch animation |

---

## `std` (default)

Enabled by default. Provides everything that requires the Rust standard library.

### What it enables

- **`AnimationDriver`** -- wall-clock animation driver using `std::time::Instant`
- **Thread-safe internals** -- `Arc`, `Mutex`-based shared state where needed
- **Callbacks** -- `on_start`, `on_update`, `on_complete` closures on `Tween` and `Timeline`
- **`StdClock`** -- real-time clock implementation

### Disabling `std`

```toml
spanda = { version = "0.9.2", default-features = false }
```

With `std` disabled, you still have access to all core primitives (`Tween`, `Spring`, `SpringN`, `KeyframeTrack`, `Timeline`, `Sequence`, `MotionPath`, `MorphPath`, `Inertia`, `DragState`), plus `ManualClock` and `MockClock`.

---

## `wasm`

Browser animation support via `requestAnimationFrame`.

```toml
spanda = { version = "0.9.2", features = ["wasm"] }
```

### What it enables

- **`RafDriver`** -- converts browser timestamps (ms) to delta-time (seconds)
- **`start_raf_loop`** -- self-scheduling rAF loop
- **Visibility handling** -- automatic pause when tab is backgrounded

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};

let mut driver = RafDriver::new();
start_raf_loop(move |ts| driver.tick(ts));
```

---

## `wasm-dom`

DOM-specific animation plugins. Implies `wasm`.

```toml
spanda = { version = "0.9.2", features = ["wasm-dom"] }
```

### What it enables

- **`FlipAnimation`** -- FLIP (First, Last, Invert, Play) layout animations
- **`SplitText`** -- inject `<span>` wrappers for per-character/word/line animation
- **`ScrollSmoother`** -- smooth scroll interpolation with configurable speed/lag
- **`Draggable`** -- make DOM elements draggable with inertia and bounds
- **`Observer`** -- unified pointer/touch/mouse event normalizer

---

## `palette`

Perceptually correct colour interpolation via the `palette` crate.

```toml
spanda = { version = "0.9.2", features = ["palette"] }
```

### What it enables

- **Colour space wrappers** -- `InLab`, `InOklch`, `InLinear` for perceptually uniform interpolation
- **Direct `Interpolate` impls** -- `Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `Oklch`, `Oklcha`, `Hsla`
- **`SpringAnimatable` impls** -- spring-animate colours in any space
- **Convenience functions** -- `lerp_in_lab`, `lerp_in_oklch`, `lerp_in_linear`

```rust
use palette::Srgba;
use spanda::colour::InLab;
use spanda::Tween;

let tween = Tween::new(
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),
    InLab(Srgba::new(0.0, 0.0, 1.0, 1.0)),
).duration(1.0).build();
```

---

## `bevy`

Bevy game engine integration.

```toml
spanda = { version = "0.9.2", features = ["bevy"] }
```

### What it enables

- **`SpandaPlugin`** -- Bevy plugin that auto-ticks `Tween` and `Spring` components each frame
- **Component derives** -- `Tween<T>`, `Spring`, `SpringN<T>` implement `bevy::prelude::Component`
- **Systems** -- `tick_tweens`, `tick_springs` run in `Update` schedule
- **Events** -- `TweenCompleted`, `SpringSettled` Bevy events

```rust
use bevy::prelude::*;
use spanda::integrations::bevy::SpandaPlugin;

App::new()
    .add_plugins(DefaultPlugins)
    .add_plugins(SpandaPlugin)
    .run();
```

---

## `split_text`

Text splitting for per-character, per-word, or per-line animations.

```toml
spanda = { version = "0.9.2", features = ["split_text"] }
```

### What it enables

- **`SplitText`** -- splits a string into characters, words, or lines
- **Index-based access** -- iterate and animate individual text segments
- **DOM injection** (with `wasm-dom`) -- wraps each segment in a `<span>` with data attributes

```rust
use spanda::split_text::{SplitText, SplitMode};

let split = SplitText::new("Hello World", SplitMode::Chars);
for (i, ch) in split.segments().iter().enumerate() {
    println!("char {i}: {ch}");
}
```

---

## `serde`

Serialisation support for all public types.

```toml
spanda = { version = "0.9.2", features = ["serde"] }
```

### What it enables

- `Serialize` and `Deserialize` derives on: `Tween<T>`, `TweenState`, `SpringConfig`, `Spring`, `SpringN<T>`, `KeyframeTrack<T>`, `Easing`, `Loop`, `PathCommand`, `MorphPath`, and all other public structs/enums.
- Useful for saving/loading animation state, network sync, or debug serialisation.

```rust
use spanda::spring::SpringConfig;

let config = SpringConfig::wobbly();
let json = serde_json::to_string(&config).unwrap();
// {"stiffness":180.0,"damping":12.0,"mass":1.0,"epsilon":0.001}
```

---

## `tokio`

Async completion support for timelines.

```toml
spanda = { version = "0.9.2", features = ["tokio"] }
```

### What it enables

- `.await` on `Timeline` completion
- Async-friendly animation sequencing

```rust
use spanda::{Timeline, Tween};

async fn animate() {
    let mut timeline = Timeline::new()
        .add("fade", Tween::new(0.0_f32, 1.0).duration(1.0).build(), 0.0);

    timeline.play().await;
    println!("Animation complete!");
}
```

---

## `gpu`

Hardware-accelerated rendering for massively parallel animation evaluation.

```toml
spanda = { version = "0.9.2", features = ["gpu"] }
```

### What it enables

- **`GpuAnimationBatch`** -- evaluate thousands of `Tween<f32>` simultaneously
- **`GpuContext`** -- wrapper for `wgpu::Device` and `wgpu::Queue`
- **CPU Fallback** -- `GpuAnimationBatch::new_auto()` falls back to a multi-threaded CPU implementation if no adapter is found

```rust
use spanda::gpu::GpuAnimationBatch;
use spanda::{Tween, Easing};

let mut batch = GpuAnimationBatch::new_auto();
batch.push(Tween::new(0.0_f32, 100.0).duration(1.0).build());

batch.tick(1.0 / 60.0);
let out = batch.read_back();
println!("First item position: {}", out[0]);
```

---

## Recommended Combinations

| Use Case | Features |
|----------|----------|
| CLI / TUI app | `default-features = false` |
| Desktop GUI (egui, iced) | `"std"` (default) |
| Web app (Leptos/Dioxus) | `"wasm"` |
| Web app with DOM animation | `"wasm", "wasm-dom"` |
| Web app with colour | `"wasm", "palette"` |
| Bevy game | `"bevy"` |
| Bevy + serialisation | `"bevy", "serde"` |
| Embedded / `no_std` | `default-features = false` |
