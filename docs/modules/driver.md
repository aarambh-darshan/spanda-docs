# AnimationDriver (RafDriver)

`requestAnimationFrame`-aware animation driver for WASM targets.

## Overview

`RafDriver` wraps `AnimationDriver` and converts browser timestamps (milliseconds from `requestAnimationFrame`) to delta-time in seconds. Includes pause/resume, time scaling, and visibility change handling (no giant dt spike when a tab is backgrounded).

Requires `features = ["wasm"]`.

---

## Quick Start

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};
use spanda::{Tween, Easing};

let mut driver = RafDriver::new();
driver.add(Tween::new(0.0_f32, 100.0).duration(1.0).easing(Easing::EaseOutCubic).build());

start_raf_loop(move |timestamp_ms| {
    driver.tick(timestamp_ms);
});
```

---

## Features

### Pause / Resume

```rust
driver.pause();
driver.is_paused();  // true
driver.resume();
```

### Time Scaling

```rust
driver.set_time_scale(0.5); // Half speed
driver.set_time_scale(2.0); // Double speed
```

### Visibility Change

```rust
// Call from document visibilitychange event
driver.on_visibility_change(document.hidden());
```

This resets the timestamp to prevent a huge dt spike when the tab comes back into focus.

---

## `start_raf_loop`

Convenience function that self-schedules a `requestAnimationFrame` loop:

```rust
pub fn start_raf_loop(mut callback: impl FnMut(f64) + 'static)
```

The callback receives the high-resolution timestamp in milliseconds. The loop continues forever — use `RafDriver::pause()` to stop ticking animations.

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
