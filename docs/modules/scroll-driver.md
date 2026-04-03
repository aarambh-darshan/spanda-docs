# ScrollDriver

Drive animations from scroll position instead of time. Maps a scroll range to animation progress, allowing scroll-linked motion, parallax effects, and reveal animations.

## Overview

`ScrollDriver` wraps a collection of animations and advances them based on a scroll position rather than elapsed time. As the user scrolls from `start` to `end`, all registered animations play from 0% to 100%. Scrolling backward reverses the animations.

This is separate from the general scroll module -- this page focuses specifically on the driver API and its usage patterns.

---

## Quick Start

```rust
use spanda::scroll::ScrollDriver;
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut driver = ScrollDriver::new(0.0, 1000.0);

let id = driver.add(
    Tween::new(0.0_f32, 100.0)
        .duration(1.0)
        .easing(Easing::EaseOutCubic)
        .build()
);

// On each scroll event
driver.set_position(scroll_y); // Animations advance proportionally
```

---

## Creating a ScrollDriver

The constructor takes the scroll range that maps to 0%--100% animation progress:

```rust
// Animations play fully between scroll positions 0 and 1000
let mut driver = ScrollDriver::new(0.0, 1000.0);

// Animations play between scroll 500 and 1500 (e.g., mid-page section)
let mut driver = ScrollDriver::new(500.0, 1500.0);
```

---

## Adding Animations

Any type implementing `Update + 'static` can be added to the driver:

```rust
use spanda::{Tween, Easing};
use spanda::spring::{Spring, SpringConfig};

let tween_id = driver.add(
    Tween::new(0.0_f32, 200.0).duration(1.0).easing(Easing::EaseOutCubic).build()
);

// KeyframeTrack, MorphPath, Timeline -- anything with Update
let timeline_id = driver.add(timeline);
```

Each `.add()` returns an `AnimationId` for later cancellation.

---

## Updating Position

Call `set_position` whenever the scroll position changes:

```rust
driver.set_position(scroll_y);
```

This internally computes the progress (`0.0` to `1.0`), converts it to a delta, and calls `update(dt)` on every registered animation. If the scroll position goes backward, animations receive negative delta, reversing their progress.

### Reading state

```rust
let progress = driver.progress();      // 0.0 to 1.0
let position = driver.position();       // Current raw scroll position
let count = driver.active_count();      // Number of active animations
let clock = driver.clock();             // Access the underlying ScrollClock
```

---

## Cancelling Animations

```rust
// Cancel a specific animation by ID
driver.cancel(tween_id);

// Cancel all animations
driver.cancel_all();
```

---

## Scroll Events & Snapping

`ScrollDriver` provides callbacks for scroll section boundaries and snapping to specific points:

```rust
// React to scroll direction events
driver.on_enter(|| println!("Entered scrolling section going down!"));
driver.on_leave(|| println!("Left scrolling section going down!"));
driver.on_enter_back(|| println!("Entered scrolling section going back up!"));
driver.on_leave_back(|| println!("Left scrolling section going back up!"));

// Find nearest snap point for scroll-snapping integration
driver.snap_points = vec![0.0, 500.0, 1000.0];
if let Some(target) = driver.nearest_snap_point() {
    // Animate scroll view to target
}
```

---

## Browser Integration (WASM)

Connect `ScrollDriver` to browser scroll events:

```rust
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;
use web_sys::window;
use spanda::scroll::ScrollDriver;
use spanda::{Tween, Easing};

pub fn setup_scroll_animation() {
    let mut driver = ScrollDriver::new(0.0, 1000.0);
    driver.add(Tween::new(0.0_f32, 1.0).duration(1.0).build());

    let window = window().unwrap();
    let closure = Closure::wrap(Box::new(move |_: web_sys::Event| {
        let scroll_y = web_sys::window().unwrap().scroll_y().unwrap() as f32;
        driver.set_position(scroll_y);
    }) as Box<dyn FnMut(_)>);

    window
        .add_event_listener_with_callback("scroll", closure.as_ref().unchecked_ref())
        .unwrap();
    closure.forget();
}
```

---

## Multiple Scroll Sections

Create separate drivers for different page sections:

```rust
let mut hero_driver = ScrollDriver::new(0.0, 500.0);
hero_driver.add(Tween::new(1.0_f32, 0.0).duration(1.0).build()); // Fade out

let mut features_driver = ScrollDriver::new(500.0, 1500.0);
features_driver.add(Tween::new(0.0_f32, 1.0).duration(1.0).build()); // Fade in

// In scroll handler
fn on_scroll(scroll_y: f32) {
    hero_driver.set_position(scroll_y);
    features_driver.set_position(scroll_y);
}
```

---

## Combining with ScrollSmoother

For smooth scroll interpolation, pair `ScrollDriver` with `ScrollSmoother`:

```rust
use spanda::scroll::ScrollDriver;
use spanda::integrations::wasm_dom::ScrollSmoother;

let mut smoother = ScrollSmoother::new(0.1, 0.05);
let mut driver = ScrollDriver::new(0.0, 2000.0);

// In rAF loop
fn tick(raw_scroll_y: f32) {
    let smooth_y = smoother.update(raw_scroll_y);
    driver.set_position(smooth_y);
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ScrollDriver` | struct | `pub struct ScrollDriver` | 0.3.0 |
| `ScrollDriver::new` | fn | `pub fn new(start: f32, end: f32) -> Self` | 0.3.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.3.0 |
| `set_position` | fn | `pub fn set_position(&mut self, position: f32)` | 0.3.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.3.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.3.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.3.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.3.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.3.0 |
| `clock` | fn | `pub fn clock(&self) -> &ScrollClock` | 0.3.0 |
| `nearest_snap_point` | fn | `pub fn nearest_snap_point(&self) -> Option<f32>` | 0.9.2 |
| `on_enter` | fn | `pub fn on_enter<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_leave` | fn | `pub fn on_leave<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_enter_back` | fn | `pub fn on_enter_back<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_leave_back` | fn | `pub fn on_leave_back<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
