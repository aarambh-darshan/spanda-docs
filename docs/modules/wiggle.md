# Wiggle

Sinusoidal oscillation easing. Adds a configurable number of sine wave oscillations to the base linear curve, creating a wiggle or vibration effect.

## Overview

`Wiggle` superimposes a sine wave on top of linear progress. The animation progresses from start to end while oscillating around the base path. Useful for attention-grabbing effects, jelly physics, or simulating vibration.

Available since v0.8.0.

---

## Quick Start

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .easing(Easing::Wiggle { frequency: 10.0, amplitude: 0.1 })
    .build();

tween.update(0.5);
let val = tween.value(); // ~50.0 with oscillation
```

---

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| `frequency` | `f32` | 0.0+ | Number of full sine wave cycles over the animation |
| `amplitude` | `f32` | 0.0 -- 1.0 | Peak deviation from the base curve |

---

## How It Works

The easing function is:

```
f(t) = t + amplitude * sin(2 * PI * frequency * t)
```

The sine wave is centred on the linear curve `f(t) = t`. At `t=0` and `t=1`, `sin(0) = 0` and `sin(2*PI*n) = 0` (for integer frequencies), so the curve starts at 0 and ends at 1.

For non-integer frequencies, the endpoint is clamped to ensure `f(1.0) = 1.0`.

---

## Parameter Effects

### Frequency

Controls how many oscillations occur:

```rust
// Gentle sway -- 2 oscillations
Easing::Wiggle { frequency: 2.0, amplitude: 0.1 }

// Standard wiggle -- 6 oscillations
Easing::Wiggle { frequency: 6.0, amplitude: 0.1 }

// Rapid vibration -- 20 oscillations
Easing::Wiggle { frequency: 20.0, amplitude: 0.05 }
```

### Amplitude

Controls the size of each oscillation:

```rust
// Subtle tremor
Easing::Wiggle { frequency: 10.0, amplitude: 0.02 }

// Noticeable wiggle
Easing::Wiggle { frequency: 10.0, amplitude: 0.1 }

// Dramatic wobble
Easing::Wiggle { frequency: 5.0, amplitude: 0.3 }
```

---

## Use Cases

### Attention indicator

```rust
use spanda::{Tween, Easing, Loop};

// Wiggle a notification badge
let mut badge_scale = Tween::new(1.0_f32, 1.0)
    .duration(0.5)
    .easing(Easing::Wiggle { frequency: 3.0, amplitude: 0.2 })
    .looping(Loop::Times(2))
    .build();
```

### Jelly button press

```rust
let mut button = Tween::new(1.0_f32, 0.95)
    .duration(0.4)
    .easing(Easing::Wiggle { frequency: 4.0, amplitude: 0.1 })
    .build();
```

### Vibration feedback

```rust
// Fast, small vibration (haptic-style visual feedback)
let mut vibrate = Tween::new(0.0_f32, 0.0)
    .duration(0.3)
    .easing(Easing::Wiggle { frequency: 15.0, amplitude: 0.05 })
    .build();
```

### Text bounce-in

```rust
use spanda::{Tween, Easing};

// Each character slides in with a wiggle
let char_tween = Tween::new(20.0_f32, 0.0)
    .duration(0.6)
    .easing(Easing::Wiggle { frequency: 3.0, amplitude: 0.15 })
    .build();
```

---

## Combining with Other Effects

### Wiggle with decay

Apply a decaying amplitude by wrapping in a custom easing:

```rust
use spanda::Easing;

let decaying_wiggle = Easing::Custom(|t| {
    let decay = 1.0 - t; // Amplitude decreases over time
    let wiggle = (10.0 * std::f32::consts::TAU * t).sin();
    t + 0.2 * decay * wiggle
});
```

### Wiggle on a curved path

Use wiggle as the easing for a motion path tween:

```rust
use spanda::path::MotionPathTween;
use spanda::motion_path::PolyPath;
use spanda::Easing;

let path = PolyPath::from_points(vec![
    [0.0, 0.0], [100.0, 50.0], [200.0, 0.0],
]);

let tween = MotionPathTween::from_polypath(path)
    .duration(1.5)
    .easing(Easing::Wiggle { frequency: 5.0, amplitude: 0.08 });
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Wiggle` | variant | `Easing::Wiggle { frequency: f32, amplitude: f32 }` | 0.8.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
