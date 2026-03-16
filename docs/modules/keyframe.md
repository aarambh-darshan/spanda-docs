# KeyframeTrack\<T\>

Multi-stop keyframe animations with per-segment easing. Define any number of (time, value) pairs with optional easing between each.

## Overview

`KeyframeTrack<T>` defines a sequence of keyframes — each is a `(time, value, easing)` tuple. Between keyframes, values are interpolated using the preceding keyframe's easing. Supports all loop modes.

---

## Quick Start

```rust
use spanda::keyframe::KeyframeTrack;
use spanda::{Easing, Loop};
use spanda::traits::Update;

let mut track = KeyframeTrack::new()
    .push(0.0, 0.0_f32)                                  // t=0.0: start at 0
    .push_with_easing(0.5, 100.0, Easing::EaseOutBounce)  // t=0.5: bounce to 100
    .push(1.0, 50.0)                                      // t=1.0: ease back to 50
    .looping(Loop::PingPong);

// Tick in your loop
track.update(dt);
let val = track.value();
```

### Multi-dimensional keyframes

```rust
let track = KeyframeTrack::new()
    .push(0.0, [0.0_f32, 0.0])
    .push_with_easing(1.0, [200.0, 0.0], Easing::EaseOutCubic)
    .push_with_easing(2.0, [200.0, 200.0], Easing::EaseInOutQuad)
    .push(3.0, [0.0, 200.0]);
```

---

## Pure evaluation

Evaluate at any time without affecting internal state:

```rust
let val = track.value_at(0.75); // Value at t=0.75 seconds
```

---

## `Keyframe<T>` struct

```rust
pub struct Keyframe<T: Animatable> {
    pub time: f32,       // Time in seconds from track start
    pub value: T,        // Value at this keyframe
    pub easing: Easing,  // Easing from THIS frame to the NEXT
}
```

---

## Loop Modes

Same as `Tween`: `Loop::Once`, `Loop::Times(n)`, `Loop::Forever`, `Loop::PingPong`.

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `KeyframeTrack<T>` | struct | `pub struct KeyframeTrack<T: Animatable>` | 0.1.0 |
| `Keyframe<T>` | struct | `pub struct Keyframe<T: Animatable> { time, value, easing }` | 0.1.0 |
| `Loop` | enum | `pub enum Loop { Once, Times(u32), Forever, PingPong }` | 0.1.0 |
| `KeyframeTrack::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `push` | fn | `pub fn push(self, time: f32, value: T) -> Self` | 0.1.0 |
| `push_with_easing` | fn | `pub fn push_with_easing(self, time: f32, value: T, easing: Easing) -> Self` | 0.1.0 |
| `looping` | fn | `pub fn looping(self, mode: Loop) -> Self` | 0.1.0 |
| `duration` | fn | `pub fn duration(&self) -> f32` | 0.1.0 |
| `value_at` | fn | `pub fn value_at(&self, t: f32) -> T` | 0.1.0 |
| `value` | fn | `pub fn value(&self) -> T` | 0.1.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
