# ExpoScale

Exponential perceptual correction easing. Maps linear progress to an exponential scale, producing motion that feels natural for values spanning large ranges (zoom levels, audio volume, frequency).

## Overview

Human perception of many physical quantities (brightness, loudness, pitch, zoom) is logarithmic, not linear. `ExpoScale` applies an exponential mapping so that animations over these quantities appear to progress at a uniform perceptual rate.

Available since v0.8.0.

---

## Quick Start

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut zoom = Tween::new(1.0_f32, 10.0)
    .duration(2.0)
    .easing(Easing::ExpoScale { start_scale: 1.0, end_scale: 10.0 })
    .build();

zoom.update(1.0); // At t=0.5, zoom is at the perceptual midpoint (~3.16)
let val = zoom.value();
```

---

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_scale` | `f32` | The scale value at t=0.0 (must be > 0) |
| `end_scale` | `f32` | The scale value at t=1.0 (must be > 0) |

The easing function computes: `output = start_scale * (end_scale / start_scale)^t`

This means the midpoint (t=0.5) is the geometric mean of start and end, not the arithmetic mean.

---

## Why Exponential Scaling

### Linear zoom (wrong)

```
t=0.0 → zoom 1x
t=0.5 → zoom 5.5x  (arithmetic mean)
t=1.0 → zoom 10x
```

The first half (1x to 5.5x) covers a 5.5x change. The second half (5.5x to 10x) covers only 1.8x. This feels like the zoom decelerates sharply.

### Exponential zoom (correct)

```
t=0.0 → zoom 1x
t=0.5 → zoom 3.16x  (geometric mean = sqrt(1 * 10))
t=1.0 → zoom 10x
```

Each half covers the same multiplicative ratio (3.16x), producing a perceptually uniform zoom.

---

## Use Cases

### Map / image zoom

```rust
use spanda::{Tween, Easing};

let zoom_tween = Tween::new(1.0_f32, 20.0)
    .duration(1.5)
    .easing(Easing::ExpoScale { start_scale: 1.0, end_scale: 20.0 })
    .build();
```

### Audio volume fade

```rust
// Volume from -60dB to 0dB (perceptually uniform loudness change)
let volume_tween = Tween::new(-60.0_f32, 0.0)
    .duration(2.0)
    .easing(Easing::ExpoScale { start_scale: 0.001, end_scale: 1.0 })
    .build();
```

### Frequency sweep

```rust
// Sweep from 20Hz to 20kHz (perceptually uniform pitch change)
let freq_tween = Tween::new(20.0_f32, 20000.0)
    .duration(3.0)
    .easing(Easing::ExpoScale { start_scale: 20.0, end_scale: 20000.0 })
    .build();
```

### Camera dolly

```rust
// Camera distance from 1m to 100m
let dolly = Tween::new(1.0_f32, 100.0)
    .duration(4.0)
    .easing(Easing::ExpoScale { start_scale: 1.0, end_scale: 100.0 })
    .build();
```

---

## Mathematical Details

The easing function is:

```
f(t) = start * (end / start) ^ t
```

Normalised to `[0, 1]` output range:

```
output(t) = (start * (end / start)^t - start) / (end - start)
```

This is equivalent to an exponential interpolation (also called "geometric interpolation" or "log-linear interpolation").

---

## Comparison with Standard Easings

| Easing | Midpoint of 1 to 100 | Best For |
|--------|----------------------|----------|
| `Linear` | 50.5 (arithmetic) | Uniform physical motion |
| `EaseInExpo` | ~1.0 (very slow start) | Dramatic acceleration |
| `ExpoScale(1, 100)` | 10.0 (geometric) | Perceptual uniformity |

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ExpoScale` | variant | `Easing::ExpoScale { start_scale: f32, end_scale: f32 }` | 0.8.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
