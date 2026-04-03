# Installation

How to add spanda to your Rust project. Covers Cargo setup, feature flags, platform-specific notes, and MSRV.

## Basic Installation

Add spanda to your `Cargo.toml`:

```toml
[dependencies]
spanda = "0.9.2"
```

Or use the Cargo CLI:

```bash
cargo add spanda
```

This gives you the default feature set (`std`), which includes wall-clock drivers, thread-safe internals, and callback support.

---

## Feature Flags Overview

spanda uses Cargo feature flags to keep the core small and enable platform-specific or optional functionality. Enable features in your `Cargo.toml`:

```toml
[dependencies]
spanda = { version = "0.9.2", features = ["wasm", "palette"] }
```

| Flag | Default | Description |
|------|---------|-------------|
| `std` | Yes | Wall-clock driver, thread-safe internals, `AnimationDriver`, callbacks |
| `serde` | No | `Serialize` / `Deserialize` derives on all public types |
| `bevy` | No | `SpandaPlugin` for Bevy 0.18.1 -- auto-ticks `Tween` and `Spring` components |
| `wasm` | No | `RafDriver` -- `requestAnimationFrame`-aware animation driver |
| `wasm-dom` | No | DOM plugins: FLIP, SplitText, ScrollSmoother, Draggable, Observer |
| `palette` | No | Colour interpolation via the `palette` crate (Lab, Oklch, linear sRGB) |
| `split_text` | No | Text splitting utilities for character/word/line animations |
| `tokio` | No | `async` / `.await` on timeline completion |

### Combining features

```toml
# Full WASM browser setup with colours
spanda = { version = "0.9.2", features = ["wasm", "wasm-dom", "palette"] }

# Bevy game engine with serialisation
spanda = { version = "0.9.2", features = ["bevy", "serde"] }

# Minimal no_std core
spanda = { version = "0.9.2", default-features = false }
```

---

## Platform Notes

### Native (Linux, macOS, Windows)

The default `std` feature works out of the box. `AnimationDriver` uses `std::time::Instant` for wall-clock deltas.

```rust
use spanda::driver::AnimationDriver;

let mut driver = AnimationDriver::new();
// driver.tick() uses wall-clock time automatically
```

### WASM (Browser)

Enable the `wasm` feature for `RafDriver`, which integrates with `requestAnimationFrame`:

```toml
spanda = { version = "0.9.2", features = ["wasm"] }
```

Add `wasm-dom` if you need DOM-specific plugins (FLIP, ScrollSmoother, etc.):

```toml
spanda = { version = "0.9.2", features = ["wasm", "wasm-dom"] }
```

### Embedded / `no_std`

Disable default features for bare-metal targets:

```toml
spanda = { version = "0.9.2", default-features = false }
```

You retain access to all core animation primitives (`Tween`, `Spring`, `SpringN`, `KeyframeTrack`, `Timeline`, `Sequence`, `MotionPath`, `MorphPath`, `Inertia`, `DragState`) plus `ManualClock` and `MockClock` for manual time control.

---

## Minimum Supported Rust Version

spanda 0.9.2 requires **Rust 1.85** or later. The MSRV is tested in CI and will only be bumped in minor version releases.

---

## Verifying the Installation

Create a quick test to verify everything works:

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

fn main() {
    let mut tween = Tween::new(0.0_f32, 1.0)
        .duration(1.0)
        .easing(Easing::EaseOutCubic)
        .build();

    tween.update(0.5);
    println!("value at 50% time: {:.3}", tween.value());
    // Prints a value between 0.0 and 1.0, shaped by the cubic curve
}
```

```bash
cargo run
```

If you see a numeric value printed without errors, spanda is installed correctly.

---

## Upgrading from Previous Versions

### From 0.7.x to 0.8.0

- The `Easing` enum gained five new parameterized variants: `RoughEase`, `SlowMo`, `ExpoScale`, `Wiggle`, `CustomBounce`. Existing match statements on `Easing` must add wildcard arms or handle the new variants.
- `SpringN<T>` now requires `SpringAnimatable` instead of `Interpolate` for the type parameter.
- The `wasm-dom` feature is now separate from `wasm`. If you were using DOM plugins, add both features.

### From 0.5.x to 0.7.0

- Colour types moved from `spanda::integrations::palette` to `spanda::colour`.
- `PolyPath` and `CompoundPath` replaced the older `SplinePath` type.
