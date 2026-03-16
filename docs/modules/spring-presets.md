# Spring Presets

Built-in `SpringConfig` presets for common animation behaviours. Each preset defines a specific combination of stiffness, damping, and mass that produces a distinct character.

## Overview

Spring presets provide ready-to-use configurations for the most common animation scenarios. Instead of tuning stiffness/damping/mass by hand, pick a preset that matches the feel you want, then adjust from there.

All presets use `mass: 1.0` and `epsilon: 0.001`.

---

## Preset Summary

| Preset | Stiffness | Damping | Settle Time | Character |
|--------|-----------|---------|-------------|-----------|
| `gentle()` | 60 | 14 | ~800ms | Slow, smooth, minimal overshoot |
| `wobbly()` | 180 | 12 | ~600ms | Fast, bouncy, visible overshoot |
| `stiff()` | 210 | 20 | ~400ms | Fast, precise, almost no bounce |
| `slow()` | 37 | 14 | ~1200ms | Very slow, relaxed, gentle drift |
| `default()` | 100 | 10 | ~700ms | Balanced general-purpose spring |

Settle time is approximate and depends on the distance to target.

---

## `gentle()`

Low stiffness with moderate damping. Produces a slow, graceful motion with very little overshoot. Good for background elements, ambient motion, and subtle transitions.

```rust
use spanda::spring::{Spring, SpringConfig};

let config = SpringConfig::gentle();
// SpringConfig { stiffness: 60.0, damping: 14.0, mass: 1.0, epsilon: 0.001 }

let mut spring = Spring::new(config);
spring.set_target(100.0);
```

**Use cases:** page transitions, tooltip appearance, scroll position smoothing, opacity fades.

---

## `wobbly()`

High stiffness with low damping. Reaches the target quickly but overshoots and bounces before settling. Creates a playful, energetic feel.

```rust
use spanda::spring::{Spring, SpringConfig};

let config = SpringConfig::wobbly();
// SpringConfig { stiffness: 180.0, damping: 12.0, mass: 1.0, epsilon: 0.001 }

let mut spring = Spring::new(config);
spring.set_target(100.0);
```

**Use cases:** button press feedback, notification badges, card flip animations, drag release.

---

## `stiff()`

High stiffness with high damping. Fast and precise with almost no overshoot. Feels responsive and controlled.

```rust
use spanda::spring::{Spring, SpringConfig};

let config = SpringConfig::stiff();
// SpringConfig { stiffness: 210.0, damping: 20.0, mass: 1.0, epsilon: 0.001 }

let mut spring = Spring::new(config);
spring.set_target(100.0);
```

**Use cases:** cursor following, slider thumb position, real-time value tracking, snapping.

---

## `slow()`

Very low stiffness with moderate damping. Takes a long time to reach the target with a gradual, drifting quality.

```rust
use spanda::spring::{Spring, SpringConfig};

let config = SpringConfig::slow();
// SpringConfig { stiffness: 37.0, damping: 14.0, mass: 1.0, epsilon: 0.001 }

let mut spring = Spring::new(config);
spring.set_target(100.0);
```

**Use cases:** parallax scrolling layers, background gradient shifts, ambient particle motion.

---

## `default()`

The `Default` implementation for `SpringConfig`. Balanced stiffness and damping for general-purpose use.

```rust
use spanda::spring::SpringConfig;

let config = SpringConfig::default();
// SpringConfig { stiffness: 100.0, damping: 10.0, mass: 1.0, epsilon: 0.001 }
```

---

## Custom Configs

Start from a preset and tweak individual values:

```rust
use spanda::spring::SpringConfig;

// Start with wobbly, but increase damping to reduce bounce
let config = SpringConfig {
    damping: 16.0,
    ..SpringConfig::wobbly()
};

// Heavy object -- same stiffness but more mass means slower acceleration
let heavy = SpringConfig {
    mass: 3.0,
    ..SpringConfig::stiff()
};

// Tight epsilon for precision-critical animations
let precise = SpringConfig {
    epsilon: 0.0001,
    ..SpringConfig::gentle()
};
```

---

## Tuning Guide

### Stiffness

Controls oscillation frequency (how fast the spring moves toward the target).

| Value | Effect |
|-------|--------|
| 30-60 | Slow, lazy motion |
| 100-150 | Moderate, balanced |
| 200-400 | Fast, snappy |
| 400+ | Very fast, potentially unstable at low frame rates |

### Damping

Controls energy dissipation (how quickly oscillation dies out).

| Value | Effect |
|-------|--------|
| 5-10 | Low damping, lots of bounce |
| 15-20 | Moderate, some overshoot |
| 25-40 | High damping, minimal overshoot |
| Critical | `2 * sqrt(stiffness * mass)` -- no oscillation at all |

### Mass

Controls inertia (resistance to acceleration). Higher mass means slower start and longer settle time.

| Value | Effect |
|-------|--------|
| 0.5 | Light, responsive |
| 1.0 | Standard (all presets) |
| 2.0-5.0 | Heavy, sluggish start |

---

## Multi-dimensional Presets

All presets work identically with `SpringN<T>`:

```rust
use spanda::spring::{SpringN, SpringConfig};
use spanda::traits::Update;

// 2D position spring with wobbly preset
let mut spring = SpringN::new(SpringConfig::wobbly(), [0.0_f32, 0.0]);
spring.set_target([200.0, 150.0]);

spring.update(1.0 / 60.0);
let [x, y] = spring.position();
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SpringConfig` | struct | `pub struct SpringConfig { stiffness, damping, mass, epsilon }` | 0.1.0 |
| `gentle` | fn | `pub fn gentle() -> SpringConfig` | 0.1.0 |
| `wobbly` | fn | `pub fn wobbly() -> SpringConfig` | 0.1.0 |
| `stiff` | fn | `pub fn stiff() -> SpringConfig` | 0.1.0 |
| `slow` | fn | `pub fn slow() -> SpringConfig` | 0.1.0 |
| `Default` | impl | `impl Default for SpringConfig` | 0.1.0 |
