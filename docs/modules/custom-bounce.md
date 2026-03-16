# CustomBounce

Configurable parabolic bounce easing. Creates a bounce effect with tunable strength and optional squash-and-stretch deformation.

## Overview

`CustomBounce` generates a bounce curve where the object "falls" and bounces multiple times before settling. Unlike the built-in `EaseOutBounce`, `CustomBounce` lets you control the bounce strength (how many bounces and their height) and adds an optional squash parameter that compresses the value at each impact point.

Available since v0.8.0.

---

## Quick Start

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 300.0)
    .duration(1.5)
    .easing(Easing::CustomBounce { strength: 0.7, squash: 3.0 })
    .build();

tween.update(0.75);
let val = tween.value();
```

---

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| `strength` | `f32` | 0.0 -- 1.0 | Controls bounce energy. Higher = more/higher bounces |
| `squash` | `f32` | 0.0+ | Squash deformation at impact. 0 = no squash, higher = more compression |

---

## How It Works

The bounce curve is composed of parabolic arcs. Each arc represents one bounce:

1. The first arc covers the largest time span and height
2. Each subsequent arc is shorter and lower (energy loss per bounce)
3. The `strength` parameter controls the restitution coefficient -- how much energy is preserved per bounce
4. At each impact point, if `squash > 0`, the output dips below the target value briefly, simulating compression

```
Value
 1.0 |      ___
     |     /   \    __
     |    /     \  /  \  _
     |   /       \/    \/
 0.0 |--/--------------------
     0.0                  1.0  Time
```

---

## Parameter Effects

### Strength

Controls how many bounces occur and their relative height:

```rust
// Minimal bounce -- settles quickly, 1-2 small bounces
Easing::CustomBounce { strength: 0.2, squash: 0.0 }

// Standard bounce -- 3-4 visible bounces
Easing::CustomBounce { strength: 0.5, squash: 0.0 }

// Energetic bounce -- 5+ bounces, long settle time
Easing::CustomBounce { strength: 0.9, squash: 0.0 }
```

### Squash

Controls the compression effect at each impact:

```rust
// No squash -- clean parabolic bounces
Easing::CustomBounce { strength: 0.7, squash: 0.0 }

// Subtle squash -- slight compression at impact
Easing::CustomBounce { strength: 0.7, squash: 1.0 }

// Exaggerated squash -- cartoon-style deformation
Easing::CustomBounce { strength: 0.7, squash: 5.0 }
```

With squash, the value briefly overshoots past the target (goes above 1.0 in normalised terms) at each impact point, then springs back. This simulates the visual effect of a ball compressing on impact.

---

## Comparison with Built-in Bounce

| Feature | `EaseOutBounce` | `CustomBounce` |
|---------|-----------------|----------------|
| Configurable strength | No | Yes |
| Squash deformation | No | Yes |
| Number of bounces | Fixed (4) | Varies with strength |
| Performance | Slightly faster | Slightly slower |

```rust
// Built-in -- fixed behaviour
Easing::EaseOutBounce

// Custom -- same general feel but tunable
Easing::CustomBounce { strength: 0.5, squash: 0.0 }
```

---

## Use Cases

### Drop animation

```rust
use spanda::{Tween, Easing};

// Object drops from height and bounces to rest
let mut drop = Tween::new(0.0_f32, 400.0)
    .duration(1.2)
    .easing(Easing::CustomBounce { strength: 0.6, squash: 2.0 })
    .build();
```

### Ball physics

```rust
// High energy ball with lots of bounces
let mut ball_y = Tween::new(0.0_f32, 300.0)
    .duration(2.0)
    .easing(Easing::CustomBounce { strength: 0.8, squash: 3.0 })
    .build();
```

### UI element entry

```rust
// Card slides in with a subtle bounce
let mut card_y = Tween::new(-100.0_f32, 0.0)
    .duration(0.8)
    .easing(Easing::CustomBounce { strength: 0.3, squash: 0.0 })
    .build();
```

### Scale bounce

```rust
// Element pops in and bounces to final size
let mut scale = Tween::new(0.0_f32, 1.0)
    .duration(0.6)
    .easing(Easing::CustomBounce { strength: 0.5, squash: 2.0 })
    .build();
```

---

## Combining Bounces in a Timeline

```rust
use spanda::{Timeline, Tween, Easing};

let bounce = Easing::CustomBounce { strength: 0.6, squash: 2.0 };

let mut timeline = Timeline::new()
    .add("y_position",
        Tween::new(0.0_f32, 300.0).duration(1.0).easing(bounce).build(),
        0.0)
    .add("scale_x",
        Tween::new(1.0_f32, 1.0).duration(1.0).easing(
            Easing::CustomBounce { strength: 0.6, squash: 4.0 }
        ).build(),
        0.0);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `CustomBounce` | variant | `Easing::CustomBounce { strength: f32, squash: f32 }` | 0.8.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
