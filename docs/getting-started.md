# Getting Started with spanda

## Installation

Add spanda to your `Cargo.toml`:

```toml
[dependencies]
spanda = "0.9.2"
```

### Feature Flags

| Flag | Default | Description |
|------|---------|-------------|
| `std` | Yes | Wall-clock driver, thread-safe internals, callbacks |
| `serde` | No | `Serialize` / `Deserialize` on all public types |
| `bevy` | No | `SpandaPlugin` for Bevy 0.18.1 — auto-ticks all `Tween` and `Spring` components |
| `wasm` | No | `RafDriver` — `requestAnimationFrame`-aware animation driver |
| `wasm-dom` | No | DOM plugins: FLIP, SplitText injection, ScrollSmoother, Draggable, Observer |
| `palette` | No | Colour interpolation via the `palette` crate (Lab, Oklch, linear sRGB) |
| `tokio` | No | `async` / `.await` on timeline completion |

#### Example with multiple features

```toml
spanda = { version = "0.9.2", features = ["wasm", "palette"] }
```

#### `no_std` usage

Disable the default `std` feature for embedded or `no_std` targets:

```toml
spanda = { version = "0.9.2", default-features = false }
```

You still get: `Tween`, `Spring`, `SpringN`, `KeyframeTrack`, `Timeline`, `Sequence`, `MotionPath`, `Easing`, `MorphPath`, `Inertia`, `DragState`, and `ManualClock` / `MockClock`.

---

## Quick Start

### 1. Basic Tween

```rust
use spanda::{Tween, Easing, Loop};
use spanda::traits::Update;

fn main() {
    let mut tween = Tween::new(0.0_f32, 100.0)
        .duration(1.5)
        .easing(Easing::EaseOutElastic)
        .looping(Loop::PingPong)
        .build();

    // Simulate a 60 fps loop
    let dt = 1.0 / 60.0;
    loop {
        tween.update(dt);
        println!("value = {:.2}", tween.value());
        if tween.is_complete() { break; }
    }
}
```

### 2. Spring Physics

```rust
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

let mut spring = Spring::new(SpringConfig::wobbly());
spring.set_target(200.0);

while !spring.is_settled() {
    spring.update(1.0 / 60.0);
    println!("pos = {:.2}, vel = {:.2}", spring.position(), spring.velocity());
}
```

### 3. Timeline Composition

```rust
use spanda::{Timeline, Tween, Easing, stagger};

let timeline = Timeline::new()
    .add("fade", Tween::new(0.0_f32, 1.0).duration(0.5).build(), 0.0)
    .add("slide", Tween::new(0.0_f32, 200.0).duration(0.8).easing(Easing::EaseOutCubic).build(), 0.2);
```

### 4. WASM / Browser

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};
use spanda::{Tween, Easing};

let mut driver = RafDriver::new();
driver.add(Tween::new(0.0_f32, 1.0).duration(1.0).build());

start_raf_loop(move |timestamp| {
    driver.tick(timestamp);
});
```

---

## Architecture Overview

spanda is built around three core traits:

| Trait | Purpose |
|-------|---------|
| `Interpolate` | Linear interpolation between two values (`lerp`) |
| `Animatable` | Blanket trait: `Interpolate + Clone + 'static` |
| `Update` | Advance an animation by `dt` seconds |

Every animation primitive (`Tween`, `KeyframeTrack`, `Spring`, `Timeline`, `MorphPath`, `Inertia`) implements `Update`. This means they can all be composed into `Timeline`, driven by `AnimationDriver`, or linked to `ScrollDriver`.

### Zero allocations in the hot path

The `update()` → `value()` cycle allocates nothing. All state lives in stack-friendly structs. Even `SpringN<[f32; 4]>` uses inline arrays.

### Pure math, no runtime

spanda does not own a render loop, event system, or DOM. It computes values — you decide how to apply them. This makes it work identically in CLI apps, Leptos, Dioxus, Bevy, or bare-metal `no_std` environments.
