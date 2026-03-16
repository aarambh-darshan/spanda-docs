# DrawSVG

Animate SVG stroke drawing using `stroke-dashoffset`. Creates tweens that animate from `path_length → 0` (draw on) or `0 → path_length` (erase).

## Overview

DrawSVG is a convenience wrapper that creates `TweenBuilder<f32>` values. Set `stroke-dasharray` to the path's total length, then apply the tween's `value()` as `stroke-dashoffset`. As the offset decreases, the stroke appears to draw itself.

---

## Quick Start

```rust
use spanda::svg_draw::{draw_on, draw_on_reverse};
use spanda::Easing;
use spanda::traits::Update;

// Draw on — stroke appears
let mut draw = draw_on(500.0)
    .duration(2.0)
    .easing(Easing::EaseInOutCubic)
    .build();

// Erase — stroke disappears
let mut erase = draw_on_reverse(500.0)
    .duration(1.0)
    .build();

// In your render loop
draw.update(dt);
let dash_offset = draw.value(); // Apply as stroke-dashoffset
```

### In the browser

```rust
// Get path length from SVG element
let path_len = svg_path_element.get_total_length();

// Set up stroke
svg_path_element.style().set_property("stroke-dasharray", &path_len.to_string());

// Each frame
svg_path_element.style().set_property("stroke-dashoffset", &draw.value().to_string());
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `draw_on` | fn | `pub fn draw_on(path_length: f32) -> TweenBuilder<f32>` | 0.8.0 |
| `draw_on_reverse` | fn | `pub fn draw_on_reverse(path_length: f32) -> TweenBuilder<f32>` | 0.8.0 |
