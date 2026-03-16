# Value Modifiers

Post-process animation output values with snapping, rounding, clamping, or custom transformations. Modifiers do not change the animation itself -- they transform the value returned by `value()`.

## Overview

Value modifiers sit between the animation engine and your code. The animation computes a raw interpolated value; the modifier transforms it before you read it. This is useful for grid snapping, pixel rounding, range clamping, or any domain-specific transformation.

Modifiers work with `Tween<T>`, `KeyframeTrack<T>`, and `MotionPathTween<T>`.

---

## Built-in Modifiers

### `snap_to(grid)`

Snaps the value to the nearest multiple of `grid`:

```rust
use spanda::{Tween, Easing, snap_to};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .build();

tween.set_modifier(snap_to(10.0));

tween.update(0.33);
// Raw value would be ~33.0, but snap_to(10) returns 30.0
let val = tween.value(); // 30.0
```

The snap formula is: `(value / grid).round() * grid`.

### `round_to(decimals)`

Rounds the value to a fixed number of decimal places:

```rust
use spanda::{Tween, round_to};

let mut tween = Tween::new(0.0_f32, 1.0)
    .duration(1.0)
    .build();

tween.set_modifier(round_to(2));

tween.update(0.333);
let val = tween.value(); // 0.33 (rounded to 2 decimal places)
```

---

## Custom Modifiers

Any `Fn(T) -> T + 'static` closure works as a modifier:

```rust
use spanda::Tween;

let mut tween = Tween::new(0.0_f32, 200.0)
    .duration(1.0)
    .build();

// Clamp to [0, 100]
tween.set_modifier(|v: f32| v.clamp(0.0, 100.0));

// Quantize to integers
tween.set_modifier(|v: f32| v.floor());

// Apply deadzone
tween.set_modifier(|v: f32| if v.abs() < 5.0 { 0.0 } else { v });
```

### Multi-dimensional modifiers

For array types, the modifier receives and returns the full array:

```rust
use spanda::Tween;

let mut tween = Tween::new([0.0_f32, 0.0], [100.0, 100.0])
    .duration(1.0)
    .build();

// Snap both axes to a 10-unit grid
tween.set_modifier(|[x, y]: [f32; 2]| {
    [(x / 10.0).round() * 10.0, (y / 10.0).round() * 10.0]
});
```

---

## Chaining Modifiers

`set_modifier` replaces the current modifier. To chain multiple transformations, compose them in a single closure:

```rust
use spanda::{Tween, snap_to, round_to};

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .build();

// Snap to grid of 5, then clamp to [10, 90]
tween.set_modifier(|v: f32| {
    let snapped = (v / 5.0).round() * 5.0;
    snapped.clamp(10.0, 90.0)
});
```

---

## Removing a Modifier

Pass an identity function or use `clear_modifier()`:

```rust
// Identity -- effectively removes the modifier
tween.set_modifier(|v: f32| v);
```

---

## Use Cases

| Scenario | Modifier |
|----------|----------|
| Pixel-perfect positioning | `snap_to(1.0)` |
| Grid-based layout | `snap_to(grid_size)` |
| Display formatting | `round_to(2)` |
| Range clamping | `\|v\| v.clamp(min, max)` |
| Deadzone filtering | `\|v\| if v.abs() < threshold { 0.0 } else { v }` |
| Logarithmic scaling | `\|v\| v.ln()` |
| Step quantization | `\|v\| (v * steps).floor() / steps` |

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `snap_to` | fn | `pub fn snap_to(grid: f32) -> impl Fn(f32) -> f32` | 0.2.0 |
| `round_to` | fn | `pub fn round_to(decimals: u32) -> impl Fn(f32) -> f32` | 0.2.0 |
| `set_modifier` | fn | `pub fn set_modifier<F: Fn(T) -> T + 'static>(&mut self, f: F)` | 0.2.0 |
