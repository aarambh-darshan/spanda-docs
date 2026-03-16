# Colour Space Wrappers

`InLab`, `InOklch`, and `InLinear` -- newtype wrappers that route colour interpolation through perceptually uniform or physically correct colour spaces.

## Overview

Standard sRGB interpolation produces visually uneven results. Red to green goes through muddy brown; brightness dips in the middle of transitions. Colour space wrappers solve this by converting to a better space before interpolating, then converting back.

Requires `features = ["palette"]`.

---

## The Problem

Direct sRGB interpolation is performed component-wise in gamma-encoded space:

```rust
// sRGB lerp: (1,0,0) to (0,1,0) at t=0.5 gives (0.5, 0.5, 0)
// This is a dark, desaturated olive -- not a vibrant midpoint
```

Perceptually uniform spaces like CIE Lab and OKLCh distribute visual differences evenly, producing midpoints that look correct to the human eye.

---

## `InLab` -- CIE L\*a\*b\*

Converts to CIE L\*a\*b\* space for interpolation. Best general-purpose choice for colour animation.

```rust
use palette::Srgba;
use spanda::colour::InLab;
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),  // red
    InLab(Srgba::new(0.0, 1.0, 0.0, 1.0)),  // green
)
.duration(1.0)
.easing(Easing::EaseInOutCubic)
.build();

tween.update(0.5);
let colour: Srgba = tween.value().0;
// Midpoint is a vibrant yellow-ish hue, not muddy brown
```

### Properties
- Perceptually uniform lightness (L\*)
- Equal distances in the space correspond to equal perceived differences
- Good for most UI colour transitions
- Avoids the dark-midpoint problem of sRGB

---

## `InOklch` -- OKLCh

Converts to OKLCh (Oklab in cylindrical coordinates) for interpolation. Preserves chroma and performs hue interpolation along the shortest arc.

```rust
use palette::Srgba;
use spanda::colour::InOklch;
use spanda::Tween;

let mut tween = Tween::new(
    InOklch(Srgba::new(1.0, 0.0, 0.0, 1.0)),  // red
    InOklch(Srgba::new(0.0, 0.0, 1.0, 1.0)),  // blue
)
.duration(1.0)
.build();
```

### Properties
- Perceptually uniform like Lab, but with explicit hue and chroma axes
- Shortest-arc hue interpolation (red to blue goes through magenta, not through yellow/green)
- Produces vibrant, saturated midpoints
- Best for gradient generation and hue rotation effects

---

## `InLinear` -- Linear sRGB

Converts to linear (gamma-decoded) sRGB for interpolation. Physically correct light blending.

```rust
use palette::Srgba;
use spanda::colour::InLinear;
use spanda::Tween;

let mut tween = Tween::new(
    InLinear(Srgba::new(0.0, 0.0, 0.0, 1.0)),  // black
    InLinear(Srgba::new(1.0, 1.0, 1.0, 1.0)),  // white
)
.duration(1.0)
.build();
```

### Properties
- Removes sRGB gamma curve before interpolation
- Midpoint of black-to-white is perceptually correct (not too dark)
- Matches how light actually mixes in the physical world
- Good for HDR workflows and light emission effects

---

## Choosing a Colour Space

| Space | Best For | Midpoint Quality | Hue Behaviour |
|-------|----------|-----------------|---------------|
| `InLab` | General UI transitions | Excellent | May shift slightly |
| `InOklch` | Gradients, hue animations | Excellent | Shortest arc rotation |
| `InLinear` | Light mixing, HDR | Good | Component-wise |
| Direct sRGB | Performance-critical | Poor (muddy) | Component-wise |

---

## Spring-Animated Colours

All wrappers implement `SpringAnimatable`, so they work with `SpringN<T>`:

```rust
use spanda::spring::{SpringN, SpringConfig};
use spanda::colour::InLab;
use palette::Srgba;

let mut spring = SpringN::new(
    SpringConfig::wobbly(),
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),
);
spring.set_target(InLab(Srgba::new(0.0, 0.0, 1.0, 1.0)));
```

---

## Convenience Functions

For one-off lerps without creating a tween:

```rust
use palette::Srgba;
use spanda::colour::{lerp_in_lab, lerp_in_oklch, lerp_in_linear};

let red = Srgba::new(1.0, 0.0, 0.0, 1.0);
let blue = Srgba::new(0.0, 0.0, 1.0, 1.0);

let mid_lab = lerp_in_lab(red, blue, 0.5);
let mid_oklch = lerp_in_oklch(red, blue, 0.5);
let mid_linear = lerp_in_linear(red, blue, 0.5);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `InLab` | struct | `pub struct InLab(pub Srgba)` | 0.7.0 |
| `InOklch` | struct | `pub struct InOklch(pub Srgba)` | 0.7.0 |
| `InLinear` | struct | `pub struct InLinear(pub Srgba)` | 0.7.0 |
| `lerp_in_lab` | fn | `pub fn lerp_in_lab(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
| `lerp_in_oklch` | fn | `pub fn lerp_in_oklch(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
| `lerp_in_linear` | fn | `pub fn lerp_in_linear(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
