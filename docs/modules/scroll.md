# ScrollDriver & ScrollClock

Scroll-linked animation system. Maps a scroll position to animation progress. No fixed duration — progress is driven by position.

## Overview

`ScrollDriver` maps a scroll position range (e.g. 0–1000 pixels) to animation progress (0.0–1.0). As the user scrolls, all registered animations advance proportionally. `ScrollClock` is the underlying clock that converts position changes to delta values.

---

## Quick Start

```rust
use spanda::scroll::ScrollDriver;
use spanda::{Tween, Easing};

let mut driver = ScrollDriver::new(0.0, 1000.0);
driver.add(Tween::new(0.0_f32, 100.0).duration(1.0).build());

// On scroll event:
driver.set_position(scroll_y);  // Automatically ticks all animations
```

### Browser integration

```rust
use wasm_bindgen::prelude::*;
use web_sys::window;

let window = window().unwrap();
let closure = Closure::wrap(Box::new(move |_event: web_sys::Event| {
    let scroll_y = window.scroll_y().unwrap() as f32;
    driver.set_position(scroll_y);
}) as Box<dyn FnMut(_)>);

window.add_event_listener_with_callback("scroll", closure.as_ref().unchecked_ref())?;
```

---

## ScrollClock

Lower-level component — converts position changes to delta time fractions:

```rust
use spanda::scroll::ScrollClock;
use spanda::clock::Clock;

let mut clock = ScrollClock::new(0.0, 1000.0);

clock.set_position(500.0);
let dt = clock.delta();       // 0.5 (half of range consumed)
let progress = clock.progress(); // 0.5

// Update range at runtime
clock.set_range(200.0, 800.0);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ScrollDriver` | struct | `pub struct ScrollDriver` | 0.3.0 |
| `ScrollClock` | struct | `pub struct ScrollClock` | 0.3.0 |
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
| `ScrollClock::new` | fn | `pub fn new(start: f32, end: f32) -> Self` | 0.3.0 |
| `set_range` | fn | `pub fn set_range(&mut self, start: f32, end: f32)` | 0.3.0 |
