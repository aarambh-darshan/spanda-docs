# RafDriver

`requestAnimationFrame`-aware animation driver for WASM browser targets. Converts browser timestamps to delta-time and manages the animation loop lifecycle.

## Overview

`RafDriver` is the primary way to run spanda animations in the browser. It wraps `AnimationDriver` and handles the conversion from browser high-resolution timestamps (milliseconds from `performance.now()`) to delta-time in seconds. It also handles tab visibility changes to prevent large time jumps when a user returns to a backgrounded tab.

Requires `features = ["wasm"]`.

---

## Quick Start

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};
use spanda::{Tween, Easing};

pub fn run() {
    let mut driver = RafDriver::new();
    driver.add(
        Tween::new(0.0_f32, 100.0)
            .duration(1.0)
            .easing(Easing::EaseOutCubic)
            .build()
    );

    start_raf_loop(move |timestamp_ms| {
        driver.tick(timestamp_ms);
    });
}
```

---

## Creating and Populating

```rust
use spanda::integrations::wasm::RafDriver;
use spanda::{Tween, Easing, Timeline};
use spanda::spring::{Spring, SpringConfig};

let mut driver = RafDriver::new();

// Add any Update-implementing animation
let tween_id = driver.add(
    Tween::new(0.0_f32, 1.0).duration(0.5).build()
);

let timeline_id = driver.add(
    Timeline::new()
        .add("a", Tween::new(0.0_f32, 100.0).duration(1.0).build(), 0.0)
);

// Returns AnimationId for later cancellation
driver.cancel(tween_id);
```

---

## The Animation Loop

### `start_raf_loop`

Self-scheduling loop that calls `requestAnimationFrame` on each frame:

```rust
use spanda::integrations::wasm::start_raf_loop;

start_raf_loop(move |timestamp_ms: f64| {
    // timestamp_ms comes from requestAnimationFrame
    driver.tick(timestamp_ms);

    // Read animation values and update the DOM
    let opacity = opacity_tween.value();
    element.style().set_property("opacity", &format!("{opacity:.3}")).ok();
});
```

The loop runs forever. Use `driver.pause()` to stop ticking animations without stopping the loop itself.

### Manual rAF loop

For more control, schedule `requestAnimationFrame` yourself:

```rust
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;
use web_sys::window;
use std::cell::RefCell;
use std::rc::Rc;

let driver = Rc::new(RefCell::new(RafDriver::new()));

let f: Rc<RefCell<Option<Closure<dyn FnMut(f64)>>>> = Rc::new(RefCell::new(None));
let g = f.clone();
let d = driver.clone();

*g.borrow_mut() = Some(Closure::wrap(Box::new(move |timestamp: f64| {
    d.borrow_mut().tick(timestamp);
    window().unwrap()
        .request_animation_frame(f.borrow().as_ref().unwrap().as_ref().unchecked_ref())
        .unwrap();
}) as Box<dyn FnMut(f64)>));

window().unwrap()
    .request_animation_frame(g.borrow().as_ref().unwrap().as_ref().unchecked_ref())
    .unwrap();
```

---

## Pause / Resume

```rust
driver.pause();
assert!(driver.is_paused());

// Animations freeze at their current values
// Calling tick() while paused is a no-op

driver.resume();
// Animations continue from where they paused
```

---

## Time Scaling

Speed up or slow down all animations globally:

```rust
driver.set_time_scale(0.5); // Half speed (slow motion)
driver.set_time_scale(2.0); // Double speed (fast forward)
driver.set_time_scale(1.0); // Normal speed
```

Time scaling multiplies the computed delta before passing it to animations.

---

## Visibility Change Handling

When a browser tab is backgrounded, `requestAnimationFrame` stops firing. When the tab returns, the next timestamp could be seconds or minutes later, causing a huge delta spike that would instantly complete all animations.

`RafDriver` handles this automatically by resetting its internal timestamp when visibility changes:

```rust
use wasm_bindgen::prelude::*;
use wasm_bindgen::JsCast;
use web_sys::{window, Document};

let document: Document = window().unwrap().document().unwrap();
let closure = Closure::wrap(Box::new(move |_: web_sys::Event| {
    let hidden = document.hidden();
    driver.on_visibility_change(hidden);
}) as Box<dyn FnMut(_)>);

document.add_event_listener_with_callback(
    "visibilitychange",
    closure.as_ref().unchecked_ref(),
).unwrap();
closure.forget();
```

---

## Managing Animations

```rust
let count = driver.active_count(); // Number of currently running animations
driver.cancel(id);                 // Remove a specific animation
driver.cancel_all();               // Remove all animations
```

Completed animations are automatically removed from the driver.

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `RafDriver` | struct | `pub struct RafDriver` | 0.5.0 |
| `RafDriver::new` | fn | `pub fn new() -> Self` | 0.5.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.5.0 |
| `tick` | fn | `pub fn tick(&mut self, timestamp_ms: f64)` | 0.5.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.5.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.5.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.5.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.5.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.5.0 |
| `is_paused` | fn | `pub fn is_paused(&self) -> bool` | 0.5.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.5.0 |
| `on_visibility_change` | fn | `pub fn on_visibility_change(&mut self, hidden: bool)` | 0.5.0 |
| `start_raf_loop` | fn | `pub fn start_raf_loop(callback: impl FnMut(f64) + 'static)` | 0.5.0 |
