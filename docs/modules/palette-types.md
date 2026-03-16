# Palette Type Implementations

Direct `Interpolate` implementations for `palette` crate colour types. Enables using palette colours directly with `Tween`, `KeyframeTrack`, and other spanda animation primitives.

## Overview

With `features = ["palette"]`, spanda provides `Interpolate` implementations for nine palette colour types. This means you can use them directly as `Tween<Srgba>`, `Tween<Lab>`, etc., without any wrapper. The interpolation happens component-wise in the colour type's native space.

For perceptually uniform interpolation regardless of the input type, use the colour space wrappers (`InLab`, `InOklch`, `InLinear`) instead.

---

## Supported Types

| Palette Type | Components | Native Space | Notes |
|-------------|------------|-------------|-------|
| `Srgba` | R, G, B, A | sRGB (gamma) | Standard web colour with alpha |
| `Srgb` | R, G, B | sRGB (gamma) | Standard web colour without alpha |
| `LinSrgba` | R, G, B, A | Linear sRGB | Gamma-decoded, physically correct |
| `LinSrgb` | R, G, B | Linear sRGB | Gamma-decoded without alpha |
| `Lab` | L\*, a\*, b\* | CIE L\*a\*b\* | Perceptually uniform, no alpha |
| `Laba` | L\*, a\*, b\*, A | CIE L\*a\*b\* | Perceptually uniform with alpha |
| `Oklch` | L, C, h | OKLCh | Perceptual with hue, no alpha |
| `Oklcha` | L, C, h, A | OKLCh | Perceptual with hue and alpha |
| `Hsla` | H, S, L, A | HSL | Hue-saturation-lightness with alpha |

---

## Usage with Tween

```rust
use palette::{Srgba, Lab, Oklch};
use spanda::{Tween, Easing};
use spanda::traits::Update;

// Direct sRGB interpolation (component-wise in gamma space)
let mut srgb_tween = Tween::new(
    Srgba::new(1.0, 0.0, 0.0, 1.0),
    Srgba::new(0.0, 0.0, 1.0, 1.0),
)
.duration(1.0)
.build();

// Direct Lab interpolation (perceptually uniform)
let mut lab_tween = Tween::new(
    Lab::new(53.23, 80.11, 67.22),
    Lab::new(32.30, 79.20, -107.86),
)
.duration(1.0)
.build();

srgb_tween.update(0.5);
lab_tween.update(0.5);
let colour_srgb: Srgba = srgb_tween.value();
let colour_lab: Lab = lab_tween.value();
```

---

## Usage with KeyframeTrack

```rust
use palette::Srgba;
use spanda::keyframe::KeyframeTrack;
use spanda::Easing;

let track = KeyframeTrack::new(vec![
    (0.0,  Srgba::new(1.0, 0.0, 0.0, 1.0), Easing::Linear),        // red at 0%
    (0.5,  Srgba::new(1.0, 1.0, 0.0, 1.0), Easing::EaseInOutCubic), // yellow at 50%
    (1.0,  Srgba::new(0.0, 1.0, 0.0, 1.0), Easing::Linear),         // green at 100%
]);
```

---

## Usage with SpringN

All palette types with `SpringAnimatable` implementations work with `SpringN`:

```rust
use palette::Srgba;
use spanda::spring::{SpringN, SpringConfig};
use spanda::traits::Update;

let mut spring = SpringN::new(
    SpringConfig::wobbly(),
    Srgba::new(1.0, 0.0, 0.0, 1.0), // red
);
spring.set_target(Srgba::new(0.0, 0.0, 1.0, 1.0)); // blue

spring.update(1.0 / 60.0);
let current: Srgba = spring.position();
```

---

## Direct vs. Wrapped Interpolation

There is an important distinction between using palette types directly and using the colour space wrappers:

### Direct (this page)
```rust
// Interpolates in sRGB gamma space (component-wise)
let tween = Tween::new(
    Srgba::new(1.0, 0.0, 0.0, 1.0),
    Srgba::new(0.0, 0.0, 1.0, 1.0),
).duration(1.0).build();
```

### Wrapped (colour space wrappers)
```rust
// Converts to Lab, interpolates, converts back to Srgba
let tween = Tween::new(
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),
    InLab(Srgba::new(0.0, 0.0, 1.0, 1.0)),
).duration(1.0).build();
```

| Approach | Input Type | Interpolation Space | Output Type | Quality |
|----------|-----------|-------------------|-------------|---------|
| Direct `Srgba` | `Srgba` | sRGB gamma | `Srgba` | Fair (muddy midpoints) |
| Direct `Lab` | `Lab` | CIE Lab | `Lab` | Excellent |
| `InLab(Srgba)` | `Srgba` | CIE Lab | `InLab` (unwrap to `Srgba`) | Excellent |

If you already have your colours in Lab or Oklch, using them directly is the best approach. If you have sRGB colours and want perceptual quality, use the wrappers.

---

## Hue Interpolation (Hsla, Oklch)

For types with a hue component (`Hsla`, `Oklch`, `Oklcha`), spanda interpolates hue along the **shortest arc**. This means red (0 degrees) to blue (240 degrees) interpolates through magenta (300 degrees), not through green (120 degrees).

```rust
use palette::Hsla;
use spanda::Tween;

let tween = Tween::new(
    Hsla::new(0.0, 1.0, 0.5, 1.0),    // red (hue 0)
    Hsla::new(240.0, 1.0, 0.5, 1.0),  // blue (hue 240)
).duration(1.0).build();
// Midpoint hue is 300 (magenta), not 120 (green)
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Interpolate for Srgba` | impl | `impl Interpolate for Srgba` | 0.7.0 |
| `Interpolate for Srgb` | impl | `impl Interpolate for Srgb` | 0.7.0 |
| `Interpolate for LinSrgba` | impl | `impl Interpolate for LinSrgba` | 0.7.0 |
| `Interpolate for LinSrgb` | impl | `impl Interpolate for LinSrgb` | 0.7.0 |
| `Interpolate for Lab` | impl | `impl Interpolate for Lab` | 0.7.0 |
| `Interpolate for Laba` | impl | `impl Interpolate for Laba` | 0.7.0 |
| `Interpolate for Oklch` | impl | `impl Interpolate for Oklch` | 0.7.0 |
| `Interpolate for Oklcha` | impl | `impl Interpolate for Oklcha` | 0.7.0 |
| `Interpolate for Hsla` | impl | `impl Interpolate for Hsla` | 0.7.0 |
