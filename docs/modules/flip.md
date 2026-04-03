# FLIP Animation

First-Last-Invert-Play animation for layout transitions. Capture element position before/after a layout change, then animate the difference.

## Overview

FLIP (First, Last, Invert, Play) is a technique for smooth layout animations. Capture the element's rect before a DOM change (`first`), make the change, capture again (`last`), then spanda computes and animates the difference — translate and scale.

Requires `features = ["wasm-dom"]`.

---

## Quick Start

```rust
use spanda::integrations::flip::{FlipState, FlipAnimation};
use spanda::Easing;
use spanda::traits::Update;

// 1. Capture FIRST state
let first = FlipState::capture(&element);

// 2. Make DOM changes (reorder, resize, etc.)
reorder_list();

// 3. Capture LAST state
let last = FlipState::capture(&element);

// 4. Create FLIP animation
let mut anim = FlipState::diff(&first, &last)
    .duration(0.4)
    .easing(Easing::EaseOutCubic)
    .build();

// 5. Play — apply CSS transform each frame
anim.update(dt);
let css = anim.css_transform(); // "translate(10px, -5px) scale(0.95, 1.02)"
element.style().set_property("transform", &css);
```

---

## `FlipState`

```rust
pub struct FlipState {
    pub x: f32,       // Left edge (px)
    pub y: f32,       // Top edge (px)
    pub width: f32,   // Width (px)
    pub height: f32,  // Height (px)
}
```

### Methods

```rust
FlipState::capture(&element)              // DOM capture via getBoundingClientRect
FlipState::from_rect(x, y, w, h)         // Manual (no DOM needed)
FlipState::diff(&first, &last)            // → FlipAnimationBuilder
```

---

## `FlipAnimation`

Contains 4 tweens: `translate_x`, `translate_y`, `scale_x`, `scale_y`.

```rust
anim.is_complete()                        // All 4 tweens done
anim.transform()                          // (tx, ty, sx, sy) tuple
anim.css_transform()                      // CSS transform string
```

### Callbacks

React to the lifecycle of the FLIP animation:

```rust
anim.on_enter(|| println!("Flip animation starting"))
    .on_leave(|| println!("Flip animation interrupted/cancelled"))
    .on_complete(|| {
        println!("Animation complete, cleaning up properties");
        element.style().remove_property("transform");
    });
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `FlipState` | struct | `pub struct FlipState { x, y, width, height }` | 0.8.0 |
| `FlipAnimationBuilder` | struct | `pub struct FlipAnimationBuilder` | 0.8.0 |
| `FlipAnimation` | struct | `pub struct FlipAnimation` | 0.8.0 |
| `FlipState::capture` | fn | `pub fn capture(element: &Element) -> Self` | 0.8.0 |
| `FlipState::from_rect` | fn | `pub fn from_rect(x: f32, y: f32, w: f32, h: f32) -> Self` | 0.8.0 |
| `FlipState::diff` | fn | `pub fn diff(first: &Self, last: &Self) -> FlipAnimationBuilder` | 0.8.0 |
| `css_transform` | fn | `pub fn css_transform(&self) -> String` | 0.8.0 |
| `transform` | fn | `pub fn transform(&self) -> (f32, f32, f32, f32)` | 0.8.0 |
| `FlipAnimation::on_enter` | fn | `pub fn on_enter<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |
| `FlipAnimation::on_leave` | fn | `pub fn on_leave<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |
| `FlipAnimation::on_complete` | fn | `pub fn on_complete<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |
