# no_std Usage

Use spanda on bare-metal, embedded, and `no_std` targets. All core animation primitives work without the standard library.

## Enabling no_std

Disable the default `std` feature:

```toml
[dependencies]
spanda = { version = "0.9.2", default-features = false }
```

This compiles spanda with `#![no_std]`, using only `core` and `alloc` (for `Vec` in paths and timelines). If your target has no allocator, see the allocation-free section below.

---

## What Works Without `std`

All core animation types are available in `no_std` mode:

| Type | Module | Notes |
|------|--------|-------|
| `Tween<T>` | `spanda::tween` | Full functionality except callbacks |
| `TweenBuilder<T>` | `spanda::tween` | All builder methods |
| `Spring` | `spanda::spring` | 1D spring physics |
| `SpringN<T>` | `spanda::spring` | Multi-dimensional springs |
| `SpringConfig` | `spanda::spring` | All presets (gentle, wobbly, stiff, slow) |
| `KeyframeTrack<T>` | `spanda::keyframe` | Multi-keyframe animation |
| `Timeline` | `spanda::timeline` | Requires `alloc` |
| `Sequence` | `spanda::timeline` | Requires `alloc` |
| `MotionPath<T>` | `spanda::path` | Requires `alloc` |
| `MorphPath` | `spanda::morph` | Requires `alloc` |
| `Inertia` / `InertiaN<T>` | `spanda::inertia` | Friction deceleration |
| `DragState` | `spanda::drag` | Drag velocity tracking |
| `Easing` | `spanda::easing` | All 38+ curves (except `Custom` fn pointer) |
| `ManualClock` | `spanda::clock` | User-driven time |
| `MockClock` | `spanda::clock` | Test-friendly clock |

### What requires `std`

These features are only available with the `std` feature enabled:

- `AnimationDriver` -- uses `std::time::Instant` for wall-clock time
- `StdClock` -- real-time system clock
- Callbacks (`on_start`, `on_update`, `on_complete`) -- use boxed closures
- Thread-safe shared state (`Arc`, `Mutex`)

---

## Manual Time Control

Without `std`, you must supply delta-time yourself. Use `ManualClock` or call `update(dt)` directly:

```rust
use spanda::{Tween, Easing};
use spanda::traits::Update;

let mut tween = Tween::new(0.0_f32, 100.0)
    .duration(1.0)
    .easing(Easing::EaseOutCubic)
    .build();

// In your main loop, compute dt from your hardware timer
let dt: f32 = compute_delta_from_timer();
tween.update(dt);
let value = tween.value();
```

### ManualClock

`ManualClock` lets you advance time explicitly:

```rust
use spanda::clock::{ManualClock, Clock};

let mut clock = ManualClock::new();
clock.advance(0.016); // Advance 16ms
let dt = clock.delta(); // Returns 0.016
```

---

## Embedded Use Cases

### Driving an LED with a tween

```rust
#![no_std]
#![no_main]

use spanda::{Tween, Easing};
use spanda::traits::Update;

// Assuming a HAL PWM driver
fn animate_led(pwm: &mut impl PwmPin) {
    let mut brightness = Tween::new(0.0_f32, 1.0)
        .duration(2.0)
        .easing(Easing::EaseInOutSine)
        .build();

    loop {
        let dt = read_hardware_timer_delta();
        brightness.update(dt);

        let duty = (brightness.value() * 65535.0) as u16;
        pwm.set_duty(duty);

        if brightness.is_complete() {
            brightness.reset();
        }
    }
}
```

### Smooth servo motion with springs

```rust
#![no_std]

use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

fn smooth_servo(servo: &mut impl ServoDriver) {
    let mut spring = Spring::new(SpringConfig::stiff());
    spring.set_target(90.0); // Target angle in degrees

    loop {
        let dt = read_hardware_timer_delta();
        spring.update(dt);

        let angle = spring.position().clamp(0.0, 180.0);
        servo.set_angle(angle);

        if spring.is_settled() {
            break;
        }
    }
}
```

---

## TUI / Ratatui Animation

spanda works well with terminal UI frameworks. Use `ManualClock` and tick from your event loop:

```rust
use spanda::{Tween, Easing};
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;
use std::time::Instant;

struct AppState {
    scroll_spring: Spring,
    fade_tween: Tween<f32>,
    last_frame: Instant,
}

impl AppState {
    fn new() -> Self {
        let mut scroll_spring = Spring::new(SpringConfig::gentle());
        scroll_spring.set_target(0.0);

        Self {
            scroll_spring,
            fade_tween: Tween::new(0.0_f32, 1.0)
                .duration(0.3)
                .easing(Easing::EaseOutCubic)
                .build(),
            last_frame: Instant::now(),
        }
    }

    fn tick(&mut self) {
        let now = Instant::now();
        let dt = now.duration_since(self.last_frame).as_secs_f32();
        self.last_frame = now;

        self.scroll_spring.update(dt);
        self.fade_tween.update(dt);
    }
}
```

---

## Allocation-Free Usage

If your target has no allocator (`#![no_std]` without `alloc`), you can still use the non-allocating types:

- `Tween<T>` -- stack-only, no heap allocation
- `Spring` / `SpringN<T>` -- stack-only with inline arrays
- `Inertia` / `InertiaN<T>` -- stack-only
- `DragState` -- stack-only
- `Easing` -- all named variants are allocation-free
- `ManualClock` / `MockClock` -- stack-only

Types that require `alloc`: `Timeline`, `Sequence`, `MotionPath`, `MorphPath`, `KeyframeTrack` (uses `Vec` internally for keyframe storage).

---

## Testing with MockClock

`MockClock` provides deterministic time for unit tests:

```rust
use spanda::clock::MockClock;
use spanda::{Tween, Easing};
use spanda::traits::Update;

#[test]
fn tween_reaches_target() {
    let mut tween = Tween::new(0.0_f32, 100.0)
        .duration(1.0)
        .build();

    // Advance exactly to completion
    tween.update(1.0);
    assert!((tween.value() - 100.0).abs() < f32::EPSILON);
    assert!(tween.is_complete());
}
```
