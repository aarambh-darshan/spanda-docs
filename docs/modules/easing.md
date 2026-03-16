# Easing

38+ easing curves for smooth animations. Standard easings, CSS cubic-bezier, steps, and advanced parameterized curves.

## Overview

Every easing function maps a progress value `t ∈ [0.0, 1.0]` to an output value, shaping how an animation accelerates and decelerates. spanda provides 30 named easings, CSS-compatible `cubic-bezier()` and `steps()`, five advanced parameterized easings, and a `Custom` escape hatch for user-defined functions.

---

## Quick Start

```rust
use spanda::Easing;

// Standard easing
let t = Easing::EaseOutElastic.apply(0.5);

// CSS cubic-bezier (equivalent to CSS `cubic-bezier(0.25, 0.1, 0.25, 1.0)`)
let t = Easing::CubicBezier(0.25, 0.1, 0.25, 1.0).apply(0.5);

// Discrete steps (equivalent to CSS `steps(5)`)
let t = Easing::Steps(5).apply(0.5);

// Custom function
let t = Easing::Custom(|t| t * t).apply(0.5);
```

### With a Tween

```rust
use spanda::{Tween, Easing};

let tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .easing(Easing::EaseInOutCubic)
    .build();
```

---

## Standard Named Easings

### Quad (power of 2)
`EaseInQuad` · `EaseOutQuad` · `EaseInOutQuad`

### Cubic (power of 3)
`EaseInCubic` · `EaseOutCubic` · `EaseInOutCubic`

### Quart (power of 4)
`EaseInQuart` · `EaseOutQuart` · `EaseInOutQuart`

### Quint (power of 5)
`EaseInQuint` · `EaseOutQuint` · `EaseInOutQuint`

### Sine
`EaseInSine` · `EaseOutSine` · `EaseInOutSine`

### Expo (exponential)
`EaseInExpo` · `EaseOutExpo` · `EaseInOutExpo`

### Circ (circular)
`EaseInCirc` · `EaseOutCirc` · `EaseInOutCirc`

### Back (overshoot)
`EaseInBack` · `EaseOutBack` · `EaseInOutBack`

### Elastic (spring-like)
`EaseInElastic` · `EaseOutElastic` · `EaseInOutElastic`

### Bounce
`EaseInBounce` · `EaseOutBounce` · `EaseInOutBounce`

---

## CSS-Compatible Easings

### `CubicBezier(x1, y1, x2, y2)`

CSS `cubic-bezier()` evaluation using Newton-Raphson + bisection fallback. Exact same output as browsers.

```rust
// CSS "ease" equivalent
Easing::CubicBezier(0.25, 0.1, 0.25, 1.0)

// CSS "ease-in-out" equivalent
Easing::CubicBezier(0.42, 0.0, 0.58, 1.0)
```

### `Steps(n)`

CSS `steps(n)` — snaps to `n` discrete jumps (jump-start semantics).

```rust
Easing::Steps(4) // 4 discrete steps: 0.25, 0.5, 0.75, 1.0
```

---

## Advanced Parameterized Easings (v0.8)

### `RoughEase`

Deterministic rough/jittery easing — adds noise to the curve. Great for organic, hand-drawn effects.

```rust
Easing::RoughEase { strength: 0.3, points: 20, seed: 42 }
```

| Parameter | Description |
|-----------|-------------|
| `strength` | Noise amplitude (0.0–1.0) |
| `points` | Number of noise samples |
| `seed` | Deterministic seed for reproducible results |

### `SlowMo`

Slow-fast-slow piecewise easing — creates a slow-motion plateau in the middle.

```rust
Easing::SlowMo { ratio: 0.7, power: 0.7, yoyo_mode: false }
```

| Parameter | Description |
|-----------|-------------|
| `ratio` | Fraction of total time spent in the slow zone (0.0–1.0) |
| `power` | Exponential curve on entry/exit (higher = sharper) |
| `yoyo_mode` | If true, returns to start at t=1.0 |

### `ExpoScale`

Perceptual exponential scale correction — useful for scaling animations where linear feels wrong.

```rust
Easing::ExpoScale { start_scale: 1.0, end_scale: 10.0 }
```

### `Wiggle`

Sinusoidal wiggle around the base linear curve.

```rust
Easing::Wiggle { frequency: 10.0, amplitude: 0.1 }
```

### `CustomBounce`

Parametric bounce with configurable strength and squash.

```rust
Easing::CustomBounce { strength: 0.7, squash: 3.0 }
```

---

## Utility Methods

```rust
// Human-readable name (useful for debug UIs, serialisation)
let name = Easing::EaseOutElastic.name(); // "EaseOutElastic"

// All named variants (useful for picker UIs or benchmarks)
let all = Easing::all_named(); // &[Easing; 30]
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Easing` | enum | `pub enum Easing { Linear, EaseInQuad, ... }` | 0.1.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
| `name` | fn | `pub fn name(&self) -> &'static str` | 0.1.0 |
| `all_named` | fn | `pub fn all_named() -> &'static [Easing]` | 0.1.0 |
| `CubicBezier` | variant | `CubicBezier(f32, f32, f32, f32)` | 0.5.0 |
| `Steps` | variant | `Steps(u32)` | 0.5.0 |
| `RoughEase` | variant | `RoughEase { strength, points, seed }` | 0.8.0 |
| `SlowMo` | variant | `SlowMo { ratio, power, yoyo_mode }` | 0.8.0 |
| `ExpoScale` | variant | `ExpoScale { start_scale, end_scale }` | 0.8.0 |
| `Wiggle` | variant | `Wiggle { frequency, amplitude }` | 0.8.0 |
| `CustomBounce` | variant | `CustomBounce { strength, squash }` | 0.8.0 |
| `Custom` | variant | `Custom(fn(f32) -> f32)` | 0.1.0 |
