# Layout Animation (spanda::layout)

Automatic FLIP-style layout animation. Tracks element geometries and computes smooth transition tweens between state changes without manual differential math.

## Overview

Animating DOM elements as they reorder, enter, or leave the screen is historically difficult because browsers calculate layout instantly. The `LayoutAnimator` implements the FLIP technique (First, Last, Invert, Play) entirely in Rust structure using pure-math `Rect` structs. 

Available since **v0.9.0**.

---

## Quick Start (Pure Math)

```rust
use spanda::layout::{LayoutAnimator, Rect};
use spanda::easing::Easing;

let mut layout = LayoutAnimator::new();

// 1. Describe the "First" state
layout.track("card-1", Rect::new(0.0, 0.0, 100.0, 50.0));
layout.track("card-2", Rect::new(0.0, 60.0, 100.0, 50.0));

// 2. Compute transitions to the "Last" state (e.g. they swapped places)
let transitions = layout.compute_transitions(
    &[
        ("card-1", Rect::new(0.0, 60.0, 100.0, 50.0)),
        ("card-2", Rect::new(0.0, 0.0, 100.0, 50.0)),
    ],
    0.4, // duration
    Easing::EaseOutCubic,
);

// 3. Tick animation loop
layout.update(0.1);

// 4. Output CSS
if let Some(css) = layout.css_transform("card-1") {
    // Outputs string like: "translate(0px, -45.3px) scale(1.0, 1.0)"
    // Apply this to the element's style component
}
```

---

## DOM Binding (WASM)

If the `wasm-dom` feature is enabled, you can pass raw `web_sys::Element` endpoints to automatically capture the bounding rect via `getBoundingClientRect()`. 

```rust
// Requires features = ["wasm-dom"]
layout.track_element(&html_element, "card-1");
```

---

## Advanced Behaviors

### List Reordering

`animate_reorder` provides a shorthand for feeding both the 'old' array of positions and the 'new' array of positions simultaneously:
```rust
layout.animate_reorder(old_rects, new_rects, 0.3, Easing::EaseOutCubic);
```

### Enter and Exit Animations

Handling elements that spontaneously appear or disappear from the tree:
- `animate_enter`: Fades/scales an element *up* from a zero-sized origin located precisely at the center of its destination rect.
- `animate_exit`: Contracts and translates the element from its current tracked rect down to a zero-sized point at its center.

### Shared Element Transitions

Morphing a hero element between two entirely distinct routes or views. The `SharedElementTransition` takes a completely abstracted source `Rect` and a target `Rect` and scales/translates them seamlessly.

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `LayoutAnimator` | struct | `pub struct LayoutAnimator` | 0.9.0 |
| `Rect` | struct | `pub struct Rect { x: f32, y: f32, width: f32, height: f32 }` | 0.9.0 |
| `LayoutAnimation` | struct | `pub struct LayoutAnimation` | 0.9.0 |
| `SharedElementTransition` | struct | `pub struct SharedElementTransition` | 0.9.0 |
| `track` | fn | `pub fn track(&mut self, id: &str, rect: Rect)` | 0.9.0 |
| `track_element` | fn | `pub fn track_element(&mut self, element: &web_sys::Element, id: &str)` (wasm-dom) | 0.9.0 |
| `compute_transitions` | fn | `pub fn compute_transitions(&mut self, new_rects: &[(&str, Rect)], duration: f32, easing: Easing) -> Vec<LayoutTransition>` | 0.9.0 |
| `animate_reorder` | fn | `pub fn animate_reorder(&mut self, old: &[(&str, Rect)], new: &[(&str, Rect)], ...)` | 0.9.0 |
| `animate_enter` | fn | `pub fn animate_enter(&mut self, id: &str, target_rect: Rect, duration: f32, easing: Easing) -> LayoutAnimation` | 0.9.0 |
| `animate_exit` | fn | `pub fn animate_exit(&mut self, id: &str, duration: f32, easing: Easing) -> Option<LayoutAnimation>` | 0.9.0 |
| `update` | fn | `pub fn update(&mut self, dt: f32)` | 0.9.0 |
| `css_transform` | fn | `pub fn css_transform(&self, id: &str) -> Option<String>` | 0.9.0 |
