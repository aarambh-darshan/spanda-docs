# ScrollClock

Position-based clock for scroll-linked animations. Converts scroll position changes into delta values suitable for the `Update` trait.

## Overview

`ScrollClock` is the low-level time source behind `ScrollDriver`. Instead of measuring wall-clock time, it maps a position range to a normalized progress value and computes deltas when the position changes. This allows the same `update(dt)` interface to work for both time-based and position-based animation.

---

## Quick Start

```rust
use spanda::scroll::ScrollClock;
use spanda::clock::Clock;

let mut clock = ScrollClock::new(0.0, 1000.0);

// User scrolls to position 500
clock.set_position(500.0);
let dt = clock.delta();       // 0.5 (half the range consumed)
let progress = clock.progress(); // 0.5

// User scrolls to position 750
clock.set_position(750.0);
let dt = clock.delta();       // 0.25 (additional quarter)
let progress = clock.progress(); // 0.75
```

---

## How It Works

`ScrollClock` maintains:
- A **range** `[start, end]` that maps to progress `[0.0, 1.0]`
- The **current position** within that range
- The **previous progress**, used to compute the delta

When you call `set_position(pos)`:
1. `pos` is clamped to `[start, end]`
2. New progress = `(pos - start) / (end - start)`
3. Delta = new progress - previous progress
4. Previous progress is updated

The delta can be negative (scrolling backward), which naturally reverses animations.

---

## Creating a ScrollClock

```rust
use spanda::scroll::ScrollClock;

// Full page scroll (0 to 3000 pixels)
let mut clock = ScrollClock::new(0.0, 3000.0);

// A specific section (starts at 500px, ends at 1500px)
let mut clock = ScrollClock::new(500.0, 1500.0);
```

---

## Updating the Range

Change the scroll range at runtime (useful for dynamic content):

```rust
let mut clock = ScrollClock::new(0.0, 1000.0);

// Content grew -- update the range
clock.set_range(0.0, 2000.0);

// Move just the start (for sticky headers, etc.)
clock.set_range(header_height, total_height);
```

---

## Using with Animations Directly

You can use `ScrollClock` to drive any `Update`-implementing animation without `ScrollDriver`:

```rust
use spanda::scroll::ScrollClock;
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut clock = ScrollClock::new(0.0, 1000.0);
let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .easing(Easing::EaseOutCubic)
    .build();

// On scroll event
fn on_scroll(scroll_y: f32, clock: &mut ScrollClock, tween: &mut Tween<f32>) {
    clock.set_position(scroll_y);
    let dt = clock.delta();
    tween.update(dt);
    let value = tween.value();
}
```

---

## Clock Trait

`ScrollClock` implements the `Clock` trait:

```rust
pub trait Clock {
    fn delta(&self) -> f32;
    fn progress(&self) -> f32;
}
```

This allows it to be used interchangeably with `ManualClock`, `MockClock`, or `StdClock` in generic code.

---

## Precision Notes

- Progress is computed as `f32`, which gives approximately 7 decimal digits of precision.
- For very large scroll ranges (tens of thousands of pixels), small scrolls may produce tiny deltas. This is normally fine for animation purposes.
- The delta is computed per `set_position` call, not per frame. If you call `set_position` multiple times per frame, only the cumulative effect matters.

---

## Comparison with ManualClock

| Feature | ScrollClock | ManualClock |
|---------|-------------|-------------|
| Input | Position (pixels, etc.) | Delta time (seconds) |
| Range | Bounded `[start, end]` | Unbounded |
| Progress | `0.0` to `1.0` | Cumulative |
| Reversible | Yes (scroll backward) | Yes (negative dt) |
| Use case | Scroll-linked animation | Tests, no_std, manual ticking |

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ScrollClock` | struct | `pub struct ScrollClock` | 0.3.0 |
| `ScrollClock::new` | fn | `pub fn new(start: f32, end: f32) -> Self` | 0.3.0 |
| `set_position` | fn | `pub fn set_position(&mut self, position: f32)` | 0.3.0 |
| `set_range` | fn | `pub fn set_range(&mut self, start: f32, end: f32)` | 0.3.0 |
| `delta` | fn | `pub fn delta(&self) -> f32` | 0.3.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.3.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.3.0 |
| `start` | fn | `pub fn start(&self) -> f32` | 0.3.0 |
| `end` | fn | `pub fn end(&self) -> f32` | 0.3.0 |
