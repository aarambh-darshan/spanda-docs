# Quick Start

Get your first animation running in under five minutes. This guide walks through a tween, a spring, scroll-linked animation, and running in WASM.

## Prerequisites

- Rust 1.75+ installed
- A new or existing Cargo project

```bash
cargo new my-animation && cd my-animation
cargo add spanda
```

---

## 1. Your First Tween

A tween interpolates a value from A to B over a fixed duration with an easing curve.

```rust
use spanda::{Tween, Easing, Loop};
use spanda::traits::Update;

fn main() {
    let mut tween = Tween::new(0.0_f32, 100.0)
        .duration(1.5)
        .easing(Easing::EaseOutElastic)
        .build();

    let dt = 1.0 / 60.0; // 60 fps
    while !tween.is_complete() {
        tween.update(dt);
        println!("value = {:.2}", tween.value());
    }
}
```

Key concepts:
- `Tween::new(start, end)` creates a `TweenBuilder`
- `.duration(secs)` sets the animation length in seconds
- `.easing(...)` applies a curve from 38+ built-in options
- `.build()` produces the final `Tween<T>`
- `update(dt)` advances by `dt` seconds; `value()` reads the current state

---

## 2. Multi-dimensional Tweens

Any type implementing `Interpolate + Clone + 'static` is `Animatable`. Arrays work out of the box:

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

fn main() {
    // Animate a 2D position
    let mut position = Tween::new([0.0_f32, 0.0], [200.0, 150.0])
        .duration(0.8)
        .easing(Easing::EaseOutCubic)
        .build();

    // Animate an RGBA colour
    let mut colour = Tween::new(
        [1.0_f32, 0.0, 0.0, 1.0],  // red
        [0.0, 0.0, 1.0, 1.0],       // blue
    )
    .duration(1.0)
    .build();

    position.update(0.4);
    colour.update(0.5);
    let [x, y] = position.value();
    let [r, g, b, a] = colour.value();
    println!("pos=({x:.1}, {y:.1}) colour=({r:.2}, {g:.2}, {b:.2}, {a:.2})");
}
```

---

## 3. Spring Physics

Springs have no fixed duration. They simulate a damped harmonic oscillator that naturally settles on its target:

```rust
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

fn main() {
    let mut spring = Spring::new(SpringConfig::wobbly());
    spring.set_target(200.0);

    let dt = 1.0 / 60.0;
    while !spring.is_settled() {
        spring.update(dt);
        println!("pos={:.1}  vel={:.1}", spring.position(), spring.velocity());
    }
}
```

Four built-in presets: `gentle()`, `wobbly()`, `stiff()`, `slow()`. Or define your own:

```rust
let config = SpringConfig {
    stiffness: 300.0,
    damping: 25.0,
    mass: 1.0,
    epsilon: 0.001,
};
let mut spring = Spring::new(config);
```

---

## 4. Composing with Timeline

`Timeline` sequences and overlaps multiple animations:

```rust
use spanda::{Timeline, Tween, Easing};
use spanda::traits::Update;

fn main() {
    let mut timeline = Timeline::new()
        .add("fade", Tween::new(0.0_f32, 1.0).duration(0.5).build(), 0.0)
        .add("slide", Tween::new(0.0_f32, 200.0).duration(0.8)
            .easing(Easing::EaseOutCubic).build(), 0.2);

    let dt = 1.0 / 60.0;
    while !timeline.is_complete() {
        timeline.update(dt);
    }
}
```

The third argument to `.add()` is the start time in seconds, allowing overlapping animations.

---

## 5. Running in WASM

For browser-based animations, enable the `wasm` feature:

```toml
[dependencies]
spanda = { version = "0.9.2", features = ["wasm"] }
wasm-bindgen = "0.2"
```

Then use `RafDriver` with `requestAnimationFrame`:

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};
use spanda::{Tween, Easing};

pub fn run_animation() {
    let mut driver = RafDriver::new();
    driver.add(
        Tween::new(0.0_f32, 1.0)
            .duration(1.0)
            .easing(Easing::EaseOutCubic)
            .build()
    );

    start_raf_loop(move |timestamp_ms| {
        driver.tick(timestamp_ms);
    });
}
```

`RafDriver` converts browser timestamps (ms) to delta-time (seconds) and handles tab visibility changes automatically.

---

## 6. Using ManualClock (Tests and no_std)

For deterministic testing or `no_std` environments, drive time yourself:

```rust
use spanda::clock::ManualClock;
use spanda::{Tween, Easing};
use spanda::traits::Update;

let clock = ManualClock::new();
let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .build();

// Advance exactly 500ms
tween.update(0.5);
assert!((tween.value() - 50.0).abs() < 0.01);
```

---

## What Next?

- **Easing curves** -- explore all 38+ options in the [Easing](modules/easing) docs
- **Feature flags** -- see [Feature Flags](feature-flags) for platform-specific setup
- **Keyframes** -- multi-stop animations with [KeyframeTrack](modules/keyframe)
- **Motion paths** -- animate along curves with [Motion Paths](modules/path)
- **Bevy integration** -- add animations to your game with [Bevy](integrations/bevy)
