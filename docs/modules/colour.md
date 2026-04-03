# Colour Interpolation

Perceptually uniform colour animation. Interpolate in Lab, Oklch, or linear sRGB colour spaces for smooth, natural transitions.

## Overview

Standard sRGB interpolation produces dark, muddy midpoints (red→green goes through brown). spanda provides colour-space-aware wrappers that convert to perceptually uniform spaces (Lab, Oklch) or physically correct linear RGB before interpolating.

Requires `features = ["palette"]`.

---

## Quick Start

```rust
use palette::Srgba;
use spanda::colour::InLab;
use spanda::{Tween, Easing};
use spanda::traits::Update;

// Interpolate red → blue in Lab space (perceptually smooth)
let mut tween = Tween::new(
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),  // red
    InLab(Srgba::new(0.0, 0.0, 1.0, 1.0)),  // blue
)
.duration(1.0)
.easing(Easing::EaseInOutCubic)
.build();

tween.update(0.5);
let colour = tween.value().0;  // Srgba
```

---

## Colour Space Wrappers

### `InLab` — CIE L\*a\*b\*

Perceptually uniform. Best for general-purpose colour animation. Avoids dark/muddy midpoints.

```rust
use spanda::colour::InLab;
let from = InLab(Srgba::new(1.0, 0.0, 0.0, 1.0));
let to = InLab(Srgba::new(0.0, 1.0, 0.0, 1.0));
```

### `InOklch` — OKLCh

Perceptually uniform with chroma and hue axes. Produces vibrant gradients with natural hue rotation (shortest arc).

```rust
use spanda::colour::InOklch;
let from = InOklch(Srgba::new(1.0, 0.0, 0.0, 1.0));
let to = InOklch(Srgba::new(0.0, 0.0, 1.0, 1.0));
```

### `InLinear` — Linear sRGB

Physically correct blending without gamma-curve artifacts. Good for HDR and light mixing.

```rust
use spanda::colour::InLinear;
let from = InLinear(Srgba::new(0.0, 0.0, 0.0, 1.0));
let to = InLinear(Srgba::new(1.0, 1.0, 1.0, 1.0));
```

---

## Convenience Functions

Direct interpolation without creating wrappers:

```rust
use spanda::colour::{lerp_in_lab, lerp_in_oklch, lerp_in_linear};

let mid = lerp_in_lab(red, blue, 0.5);   // Lab midpoint
let mid = lerp_in_oklch(red, blue, 0.5); // Oklch midpoint
let mid = lerp_in_linear(red, blue, 0.5); // Linear RGB midpoint
```

---

## Parsing Colours

Spanda provides utilities to parse strings into `Srgba` colors. It supports hex codes (3, 4, 6, or 8 digits) and standard CSS named colors.

```rust
use spanda::colour::{parse_hex, parse_named, parse_color};

let hex_red = parse_hex("#FF0000").unwrap();
let named_blue = parse_named("blue").unwrap();

// Auto-detect format
let transparent = parse_color("transparent").unwrap();
let also_red = parse_color("#f00").unwrap();
```

---

## Spring-animated colours

All colour wrappers implement `SpringAnimatable`:

```rust
use spanda::spring::{SpringN, SpringConfig};
use spanda::colour::InLab;

let mut spring = SpringN::new(
    SpringConfig::wobbly(),
    InLab(Srgba::new(1.0, 0.0, 0.0, 1.0)),
);
spring.set_target(InLab(Srgba::new(0.0, 0.0, 1.0, 1.0)));
```

---

## Direct `Interpolate` impls

With the `palette` feature, these types get direct `Interpolate` implementations (component-wise lerp):

`Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `Oklch`, `Oklcha`, `Hsla`

This means you can use them directly with `Tween` without any wrapper — but the interpolation happens in that type's native space.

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
| `parse_hex` | fn | `pub fn parse_hex(s: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |
| `parse_named` | fn | `pub fn parse_named(name: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |
| `parse_color` | fn | `pub fn parse_color(s: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |
