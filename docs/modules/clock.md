# Clock & Driver

Time abstractions and animation orchestration. `Clock` provides delta time; `AnimationDriver` manages multiple concurrent animations.

## Overview

spanda separates **time** from **animation**. Clocks provide `dt` (delta time in seconds). Drivers tick multiple animations with that `dt`. This lets you use wall-clock time, manual time, scroll position, or anything else as the time source.

---

## Clocks

### `Clock` trait

```rust
pub trait Clock {
    /// Seconds elapsed since the last call to `delta()`.
    fn delta(&mut self) -> f32;
}
```

### `WallClock` (std only)

Real-time clock using `std::time::Instant`:

```rust
use spanda::clock::WallClock;

let mut clock = WallClock::new();
loop {
    let dt = clock.delta();
    // dt ≈ 0.016 at 60fps
}
```

### `ManualClock`

You control time — advance it explicitly:

```rust
use spanda::clock::ManualClock;

let mut clock = ManualClock::new();
clock.advance(0.1);        // accumulate 100ms
let dt = clock.delta();     // returns 0.1, resets accumulator
```

### `MockClock`

Fixed time step — deterministic for tests:

```rust
use spanda::clock::MockClock;

let mut clock = MockClock::new(1.0 / 60.0);
let dt = clock.delta(); // always returns 0.01667
```

---

## Drivers

### `AnimationDriver`

Manages a set of active animations. Completed animations are removed automatically:

```rust
use spanda::driver::AnimationDriver;
use spanda::clock::WallClock;
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut driver = AnimationDriver::new();
let mut clock = WallClock::new();

let id = driver.add(Tween::new(0.0_f32, 100.0).duration(1.0).build());

loop {
    driver.tick(clock.delta());
    if driver.active_count() == 0 { break; }
}

// Cancel specific animation
driver.cancel(id);

// Cancel everything
driver.cancel_all();
```

### `AnimationDriverArc` (std only)

Thread-safe wrapper using `Arc<Mutex<>>`:

```rust
use spanda::driver::AnimationDriverArc;

let driver = AnimationDriverArc::new();
let d2 = driver.clone(); // cheaply cloneable

// From another thread
d2.add(tween);
d2.tick(dt);
```

---

## WASM: `RafDriver`

`requestAnimationFrame`-aware driver for web targets. Requires `features = ["wasm"]`.

```rust
use spanda::integrations::wasm::{RafDriver, start_raf_loop};

let mut raf = RafDriver::new();
raf.add(tween);

start_raf_loop(move |timestamp_ms| {
    raf.tick(timestamp_ms);
});
```

Features: pause/resume, time scaling, visibility change handling (caps dt when tab is backgrounded).

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Clock` | trait | `pub trait Clock { fn delta(&mut self) -> f32; }` | 0.1.0 |
| `WallClock` | struct | `pub struct WallClock` | 0.1.0 |
| `ManualClock` | struct | `pub struct ManualClock` | 0.1.0 |
| `MockClock` | struct | `pub struct MockClock` | 0.1.0 |
| `AnimationDriver` | struct | `pub struct AnimationDriver` | 0.1.0 |
| `AnimationId` | struct | `pub struct AnimationId(u64)` | 0.1.0 |
| `AnimationDriverArc` | struct | `pub struct AnimationDriverArc` | 0.1.0 |
| `AnimationDriver::add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.1.0 |
| `tick` | fn | `pub fn tick(&mut self, dt: f32)` | 0.1.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.1.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.1.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.1.0 |
| `RafDriver` | struct | `pub struct RafDriver` | 0.5.0 |
| `start_raf_loop` | fn | `pub fn start_raf_loop(callback: impl FnMut(f64) + 'static)` | 0.5.0 |
