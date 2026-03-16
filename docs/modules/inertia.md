# Inertia & InertiaN\<T\>

Velocity-based deceleration physics. Unlike tweens, inertia has no fixed target — it decelerates from an initial velocity using friction until settled.

## Overview

`Inertia` simulates a puck on ice — you give it a push (velocity) and it slides to a stop based on friction. Useful for scroll momentum, fling gestures, swipe-to-dismiss, and throw physics. `InertiaN<T>` extends this to any number of dimensions.

---

## Quick Start

```rust
use spanda::inertia::{Inertia, InertiaConfig};
use spanda::traits::Update;

let mut inertia = Inertia::new(InertiaConfig::default_flick())
    .with_velocity(500.0)    // pixels per second
    .with_position(100.0);   // starting position

while !inertia.is_settled() {
    inertia.update(1.0 / 60.0);
    println!("pos={:.1} vel={:.1}", inertia.position(), inertia.velocity());
}
```

### Multi-dimensional

```rust
use spanda::inertia::{InertiaN, InertiaConfig};

let mut inertia = InertiaN::new(InertiaConfig::snappy(), [0.0_f32, 0.0])
    .with_velocity([300.0, -200.0]);

inertia.update(dt);
let [x, y] = inertia.position();
```

---

## Presets

| Preset | Friction | Character |
|--------|----------|-----------|
| `default_flick()` | 0.05 | Moderate deceleration |
| `heavy()` | 0.02 | Long coast, slow stop |
| `snappy()` | 0.1 | Quick stop |

### Custom config

```rust
let config = InertiaConfig {
    friction: 0.03,      // 0.0 = no friction, 1.0 = instant stop
    epsilon: 0.5,        // velocity threshold for "settled"
};
```

---

## Impulse (Kick)

Restart the animation with a new velocity at any time:

```rust
inertia.kick(800.0); // New impulse — restarts deceleration
```

---

## Physics Model

Frame-rate independent exponential decay:

```
velocity *= (1 - friction) ^ (dt * 60)
position += velocity * dt
```

At `friction = 0.05`, the velocity halves roughly every 230ms at 60fps.

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Inertia` | struct | `pub struct Inertia` | 0.8.0 |
| `InertiaN<T>` | struct | `pub struct InertiaN<T: SpringAnimatable>` | 0.8.0 |
| `InertiaConfig` | struct | `pub struct InertiaConfig { friction, epsilon }` | 0.8.0 |
| `Inertia::new` | fn | `pub fn new(config: InertiaConfig) -> Self` | 0.8.0 |
| `with_velocity` | fn | `pub fn with_velocity(self, velocity: f32) -> Self` | 0.8.0 |
| `with_position` | fn | `pub fn with_position(self, position: f32) -> Self` | 0.8.0 |
| `kick` | fn | `pub fn kick(&mut self, velocity: f32)` | 0.8.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.8.0 |
| `velocity` | fn | `pub fn velocity(&self) -> f32` | 0.8.0 |
| `is_settled` | fn | `pub fn is_settled(&self) -> bool` | 0.8.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.8.0 |
| `default_flick` | fn | `pub fn default_flick() -> InertiaConfig` | 0.8.0 |
| `heavy` | fn | `pub fn heavy() -> InertiaConfig` | 0.8.0 |
| `snappy` | fn | `pub fn snappy() -> InertiaConfig` | 0.8.0 |
