# SlowMo

Piecewise easing with slow-motion plateau. Creates a fast-slow-fast pattern using power curves at the edges and a linear (or near-linear) middle section.

## Overview

`SlowMo` divides the animation into three phases: a quick ease-in, a slow middle section, and a quick ease-out. The slow middle section covers a configurable ratio of the total time. This produces a cinematic slow-motion effect where the action pauses briefly at its most interesting point.

Available since v0.8.0.

---

## Quick Start

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(2.0)
    .easing(Easing::SlowMo {
        ratio: 0.7,
        power: 0.7,
        yoyo_mode: false,
    })
    .build();

tween.update(1.0);
let val = tween.value();
```

---

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| `ratio` | `f32` | 0.0 -- 1.0 | Fraction of time spent in the slow zone |
| `power` | `f32` | 0.0+ | Exponential curve on entry/exit edges. Higher = sharper transition |
| `yoyo_mode` | `bool` | -- | If true, returns to start value at t=1.0 (round trip) |

---

## How It Works

The time range `[0.0, 1.0]` is split into three zones:

```
|-- edge --|------- slow zone -------|-- edge --|
0.0       0.15                      0.85       1.0
           (for ratio=0.7)
```

1. **Entry edge** `[0, (1-ratio)/2]`: Power curve from 0 accelerating to the slow zone speed
2. **Slow zone** `[(1-ratio)/2, (1+ratio)/2]`: Nearly linear at reduced speed
3. **Exit edge** `[(1+ratio)/2, 1]`: Power curve decelerating from the slow zone back to 1.0

The `power` parameter controls how steep the edges are. Higher values produce more abrupt transitions into and out of the slow zone.

---

## Parameter Effects

### Ratio

Controls how much time is spent in the slow zone:

```rust
// Short pause -- 30% of time in slow zone
Easing::SlowMo { ratio: 0.3, power: 0.7, yoyo_mode: false }

// Standard -- 70% of time in slow zone
Easing::SlowMo { ratio: 0.7, power: 0.7, yoyo_mode: false }

// Almost entirely slow -- 95% of time in slow zone
Easing::SlowMo { ratio: 0.95, power: 0.7, yoyo_mode: false }
```

### Power

Controls edge steepness:

```rust
// Gentle transition into slow zone
Easing::SlowMo { ratio: 0.7, power: 0.2, yoyo_mode: false }

// Standard transition
Easing::SlowMo { ratio: 0.7, power: 0.7, yoyo_mode: false }

// Sharp, abrupt transition
Easing::SlowMo { ratio: 0.7, power: 2.0, yoyo_mode: false }
```

### Yoyo Mode

When `yoyo_mode` is true, the animation returns to its start value at t=1.0:

```rust
// Normal: 0 → 100 over the duration
Easing::SlowMo { ratio: 0.7, power: 0.7, yoyo_mode: false }

// Yoyo: 0 → 50 → 0 over the duration (round trip)
Easing::SlowMo { ratio: 0.7, power: 0.7, yoyo_mode: true }
```

Yoyo mode is useful for "peek" animations where an element briefly appears and then retreats.

---

## Use Cases

| Effect | Suggested Config |
|--------|-----------------|
| Cinematic slow-mo | `ratio: 0.7, power: 0.7` |
| Dramatic pause | `ratio: 0.9, power: 1.5` |
| Gentle deceleration | `ratio: 0.5, power: 0.3` |
| Quick peek animation | `ratio: 0.6, power: 0.7, yoyo_mode: true` |
| Text reveal with emphasis | `ratio: 0.4, power: 1.0` |

---

## Example: Camera Slow Motion

```rust
use spanda::{Tween, Easing, Timeline};

let mut timeline = Timeline::new()
    .add("camera_zoom",
        Tween::new(1.0_f32, 2.0)
            .duration(3.0)
            .easing(Easing::SlowMo { ratio: 0.6, power: 0.8, yoyo_mode: false })
            .build(),
        0.0)
    .add("camera_pan",
        Tween::new(0.0_f32, 500.0)
            .duration(3.0)
            .easing(Easing::SlowMo { ratio: 0.6, power: 0.8, yoyo_mode: false })
            .build(),
        0.0);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SlowMo` | variant | `Easing::SlowMo { ratio: f32, power: f32, yoyo_mode: bool }` | 0.8.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
