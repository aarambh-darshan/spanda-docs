# Spring & SpringN\<T\>

Physics-based spring animations. `Spring` for 1D values, `SpringN<T>` for multi-dimensional (2D, 3D, 4D). Four built-in presets.

## Overview

Unlike tweens, springs have no fixed duration — they simulate a damped harmonic oscillator that naturally settles on its target. Set a target, call `update(dt)`, and the spring will overshoot, bounce, and settle based on its stiffness, damping, and mass.

---

## Quick Start

### 1D Spring

```rust
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

let mut spring = Spring::new(SpringConfig::wobbly());
spring.set_target(200.0);

while !spring.is_settled() {
    spring.update(1.0 / 60.0);
    println!("pos={:.1} vel={:.1}", spring.position(), spring.velocity());
}
```

### Multi-dimensional Spring

```rust
use spanda::spring::{SpringN, SpringConfig};
use spanda::traits::Update;

let mut spring = SpringN::new(SpringConfig::gentle(), [0.0_f32, 0.0]);
spring.set_target([200.0, 150.0]);

spring.update(1.0 / 60.0);
let [x, y] = spring.position();
```

---

## Presets

| Preset | Stiffness | Damping | Character |
|--------|-----------|---------|-----------|
| `gentle()` | 60 | 14 | Slow, smooth, minimal overshoot |
| `wobbly()` | 180 | 12 | Fast, bouncy, visible overshoot |
| `stiff()` | 210 | 20 | Fast, precise, almost no bounce |
| `slow()` | 37 | 14 | Very slow, relaxed, gentle |

### Custom config

```rust
let config = SpringConfig {
    stiffness: 300.0,
    damping: 25.0,
    mass: 1.0,
    epsilon: 0.001,
};
```

---

## `SpringConfig`

```rust
pub struct SpringConfig {
    pub stiffness: f32,  // "Tightness" — higher = faster oscillation (default: 100.0)
    pub damping: f32,    // Resistance — higher = less bounce (default: 10.0)
    pub mass: f32,       // Inertia — higher = slower start (default: 1.0)
    pub epsilon: f32,    // Settled threshold (default: 0.001)
}
```

---

## `SpringAnimatable` trait

For `SpringN<T>`, the type `T` must implement `SpringAnimatable`:

```rust
pub trait SpringAnimatable: Clone + 'static {
    fn to_components(&self) -> Vec<f32>;
    fn from_components(components: &[f32]) -> Self;
}
```

Built-in implementations: `f32`, `[f32; 2]`, `[f32; 3]`, `[f32; 4]`.

With `palette` feature: `Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `InLab`, `InOklch`, `InLinear`.

---

## Physics Notes

- Uses **semi-implicit Euler** integration
- Sub-steps at **120 Hz minimum** for numerical stability
- `serde` derive available with `features = ["serde"]`
- `bevy::Component` derive available with `features = ["bevy"]`

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Spring` | struct | `pub struct Spring` | 0.1.0 |
| `SpringN<T>` | struct | `pub struct SpringN<T: SpringAnimatable>` | 0.5.0 |
| `SpringConfig` | struct | `pub struct SpringConfig { stiffness, damping, mass, epsilon }` | 0.1.0 |
| `SpringAnimatable` | trait | `pub trait SpringAnimatable: Clone + 'static` | 0.5.0 |
| `Spring::new` | fn | `pub fn new(config: SpringConfig) -> Self` | 0.1.0 |
| `with_position` | fn | `pub fn with_position(self, pos: f32) -> Self` | 0.1.0 |
| `set_target` | fn | `pub fn set_target(&mut self, target: f32)` | 0.1.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.1.0 |
| `velocity` | fn | `pub fn velocity(&self) -> f32` | 0.1.0 |
| `is_settled` | fn | `pub fn is_settled(&self) -> bool` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
| `gentle` | fn | `pub fn gentle() -> SpringConfig` | 0.1.0 |
| `wobbly` | fn | `pub fn wobbly() -> SpringConfig` | 0.1.0 |
| `stiff` | fn | `pub fn stiff() -> SpringConfig` | 0.1.0 |
| `slow` | fn | `pub fn slow() -> SpringConfig` | 0.1.0 |
| `SpringN::new` | fn | `pub fn new(config: SpringConfig, initial: T) -> Self` | 0.5.0 |
| `position_components` | fn | `pub fn position_components(&self) -> &[f32]` | 0.5.0 |
| `velocity_components` | fn | `pub fn velocity_components(&self) -> &[f32]` | 0.5.0 |
