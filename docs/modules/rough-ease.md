# RoughEase

Deterministic noise-based easing. Adds controlled jitter to an animation curve for organic, hand-drawn, or glitch effects. Uses a hash-based PRNG for reproducible results.

## Overview

`RoughEase` generates a set of noise samples along the easing curve, then interpolates between them. The result is a curve that follows the general shape of a linear ease but with random bumps and dips. Because it uses a seed-based PRNG (not `rand`), the output is fully deterministic -- same seed, same noise pattern every time.

Available since v0.8.0.

---

## Quick Start

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .easing(Easing::RoughEase {
        strength: 0.3,
        points: 20,
        seed: 42,
    })
    .build();

tween.update(0.5);
let val = tween.value(); // ~50.0 plus/minus noise
```

---

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| `strength` | `f32` | 0.0 -- 1.0 | Amplitude of noise. 0.0 = no noise (same as Linear), 1.0 = maximum deviation |
| `points` | `u32` | 1+ | Number of noise samples. More points = higher frequency noise |
| `seed` | `u32` | any | Deterministic seed for the PRNG. Same seed = same curve |

---

## Parameter Effects

### Strength

Controls how far the curve deviates from the base linear path:

```rust
// Subtle texture -- barely noticeable wobble
Easing::RoughEase { strength: 0.05, points: 20, seed: 42 }

// Moderate roughness -- visible jitter
Easing::RoughEase { strength: 0.3, points: 20, seed: 42 }

// Maximum chaos -- large deviations
Easing::RoughEase { strength: 1.0, points: 20, seed: 42 }
```

### Points

Controls noise frequency. More points create finer-grained noise:

```rust
// Low frequency -- broad, gentle waves
Easing::RoughEase { strength: 0.3, points: 5, seed: 42 }

// Medium frequency -- standard rough effect
Easing::RoughEase { strength: 0.3, points: 20, seed: 42 }

// High frequency -- rapid jitter
Easing::RoughEase { strength: 0.3, points: 100, seed: 42 }
```

### Seed

Different seeds produce different noise patterns. Use the same seed for reproducible animations:

```rust
// These produce identical curves
let a = Easing::RoughEase { strength: 0.3, points: 20, seed: 42 };
let b = Easing::RoughEase { strength: 0.3, points: 20, seed: 42 };
assert_eq!(a.apply(0.5), b.apply(0.5));

// Different seed = different curve
let c = Easing::RoughEase { strength: 0.3, points: 20, seed: 99 };
// c.apply(0.5) will differ from a.apply(0.5)
```

---

## How It Works

1. On first evaluation, the PRNG generates `points` noise values in `[-strength, +strength]`
2. These are distributed evenly along `t` in `[0.0, 1.0]`
3. The base curve is linear: `f(t) = t`
4. Each noise sample offsets the base value: `f(t) = t + noise[i]`
5. Between samples, cubic interpolation produces a smooth wobble
6. The curve is clamped to ensure `f(0) = 0` and `f(1) = 1`

---

## Use Cases

| Effect | Suggested Config |
|--------|-----------------|
| Hand-drawn sketch feel | `strength: 0.05, points: 30` |
| Film grain / texture | `strength: 0.1, points: 50` |
| Nervous tremor | `strength: 0.15, points: 15` |
| Glitch effect | `strength: 0.5, points: 8` |
| Earthquake shake | `strength: 0.8, points: 10` |

---

## Combining with Other Easings

Apply `RoughEase` on top of another easing by chaining with `Custom`:

```rust
use spanda::Easing;

let base = Easing::EaseOutCubic;
let rough = Easing::RoughEase { strength: 0.1, points: 20, seed: 42 };

// Compose: apply cubic first, then add roughness
let combined = Easing::Custom(move |t| {
    let smooth = base.apply(t);
    let noise = rough.apply(t) - t; // Extract just the noise component
    (smooth + noise).clamp(0.0, 1.0)
});
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `RoughEase` | variant | `Easing::RoughEase { strength: f32, points: u32, seed: u32 }` | 0.8.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
