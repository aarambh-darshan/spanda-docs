# Tween\<T\>

The foundational animation primitive. Interpolates any `Animatable` value from A to B over a duration with easing.

## Overview

`Tween<T>` is spanda's workhorse. It takes a start value, an end value, a duration, and an easing curve, then produces smooth intermediate values as you call `update(dt)`. Supports delay, time scaling, looping (including ping-pong), pause/resume, seek, reverse, callbacks, and value modifiers.

---

## Quick Start

```rust
use spanda::{Tween, Easing, Loop};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.5)
    .easing(Easing::EaseOutElastic)
    .looping(Loop::PingPong)
    .build();

// In your render loop
tween.update(dt);
let val = tween.value();  // 0.0 → 100.0 → 0.0 …
```

### Multi-dimensional

```rust
// 2D position
let mut pos = Tween::new([0.0_f32, 0.0], [200.0, 150.0])
    .duration(0.8)
    .easing(Easing::EaseOutCubic)
    .build();

// RGBA colour
let mut colour = Tween::new([1.0, 0.0, 0.0, 1.0_f32], [0.0, 0.0, 1.0, 1.0])
    .duration(1.0)
    .build();
```

---

## Builder Pattern

All tweens are constructed through `TweenBuilder`:

```rust
let tween = Tween::new(start, end)      // → TweenBuilder<T>
    .duration(1.0)                        // seconds (default: 1.0)
    .easing(Easing::EaseOutCubic)         // default: Linear
    .delay(0.5)                           // wait before starting (default: 0.0)
    .time_scale(2.0)                      // 2× speed (default: 1.0)
    .looping(Loop::Forever)               // default: Once
    .build();                             // → Tween<T>
```

---

## Playback Control

```rust
tween.pause();                  // Freeze at current position
tween.resume();                 // Continue from where paused
tween.seek(0.5);                // Jump to 50% progress
tween.reverse();                // Swap start↔end and reset
tween.reset();                  // Back to the beginning
tween.set_time_scale(0.5);     // Half speed
```

---

## State Machine

```rust
match tween.state() {
    TweenState::Waiting   => { /* in delay period */ }
    TweenState::Running   => { /* actively animating */ }
    TweenState::Completed => { /* done */ }
    TweenState::Paused    => { /* manually paused */ }
}
```

---

## Callbacks (std only)

```rust
tween.on_start(|| println!("Animation started!"));
tween.on_update(|val| println!("Current: {val:.2}"));
tween.on_repeat(|count| println!("Repeating for the {count} time!"));
tween.on_reverse_complete(|| println!("Ping-pong reversed complete!"));
tween.on_complete(|| println!("Done!"));
```

---

## Value Modifiers

Transform the output value without changing the animation:

```rust
use spanda::{snap_to, round_to};

// Snap to grid of 10
tween.set_modifier(snap_to(10.0));

// Round to 2 decimal places
tween.set_modifier(round_to(2));

// Custom modifier
tween.set_modifier(|v: f32| v.max(0.0)); // clamp to positive
```

---

## Loop Modes

```rust
use spanda::Loop;

Loop::Once          // Play once and stop
Loop::Times(3)      // Play 3 times
Loop::Forever       // Loop indefinitely
Loop::PingPong      // Forward → backward → forward …
```

---

## GSAP-Style Aliases

```rust
// These are all equivalent:
Tween::new(from, to)
Tween::from_to(from, to)
Tween::from(from, to)

// Immediately set a value without animating (0-duration):
Tween::set(value)
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Tween<T>` | struct | `pub struct Tween<T: Animatable>` | 0.1.0 |
| `TweenBuilder<T>` | struct | `pub struct TweenBuilder<T: Animatable>` | 0.1.0 |
| `TweenState` | enum | `pub enum TweenState { Waiting, Running, Completed, Paused }` | 0.1.0 |
| `Tween::new` | fn | `pub fn new(start: T, end: T) -> TweenBuilder<T>` | 0.1.0 |
| `Tween::from_to` | fn | `pub fn from_to(from: T, to: T) -> TweenBuilder<T>` | 0.1.0 |
| `value` | fn | `pub fn value(&self) -> T` | 0.1.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.1.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.1.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.1.0 |
| `reverse` | fn | `pub fn reverse(&mut self)` | 0.1.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.1.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
| `state` | fn | `pub fn state(&self) -> &TweenState` | 0.1.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.1.0 |
| `on_start` | fn | `pub fn on_start<F: FnMut() + 'static>(&mut self, f: F)` | 0.1.0 |
| `on_update` | fn | `pub fn on_update<F: FnMut(T) + 'static>(&mut self, f: F)` | 0.1.0 |
| `on_repeat` | fn | `pub fn on_repeat<F: FnMut(u32) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_reverse_complete` | fn | `pub fn on_reverse_complete<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_complete` | fn | `pub fn on_complete<F: FnMut() + 'static>(&mut self, f: F)` | 0.1.0 |
| `set` | fn | `pub fn set(value: T) -> Tween<T>` | 0.9.2 |
| `set_modifier` | fn | `pub fn set_modifier<F: Fn(T) -> T + 'static>(&mut self, f: F)` | 0.2.0 |
| `snap_to` | fn | `pub fn snap_to(grid: f32) -> impl Fn(f32) -> f32` | 0.2.0 |
| `round_to` | fn | `pub fn round_to(decimals: u32) -> impl Fn(f32) -> f32` | 0.2.0 |
