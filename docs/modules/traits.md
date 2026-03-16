# Traits

Core trait system that powers all of spanda's animation primitives.

## Overview

spanda's animation system is built on three foundational traits. Any type that implements `Interpolate + Clone + 'static` automatically becomes `Animatable` and can be used with `Tween`, `KeyframeTrack`, `Timeline`, and more.

---

## `Interpolate`

Linear interpolation between two values.

```rust
pub trait Interpolate: Sized {
    /// Return the value that is `t` of the way from `self` to `other`.
    /// `t` is a normalised progress in [0.0, 1.0].
    fn lerp(&self, other: &Self, t: f32) -> Self;
}
```

### Built-in implementations

| Type | Behaviour |
|------|-----------|
| `f32` | Standard linear interpolation |
| `f64` | Standard linear interpolation |
| `i32` | Interpolates as f32, rounds to nearest integer |
| `[f32; 2]` | Per-component lerp (2D vector) |
| `[f32; 3]` | Per-component lerp (3D vector / RGB) |
| `[f32; 4]` | Per-component lerp (4D vector / RGBA) |

With `features = ["palette"]`, also implemented for: `Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `Oklch`, `Oklcha`, `Hsla`.

### Implementing for custom types

```rust
use spanda::traits::Interpolate;

#[derive(Clone)]
struct Rect { x: f32, y: f32, w: f32, h: f32 }

impl Interpolate for Rect {
    fn lerp(&self, other: &Self, t: f32) -> Self {
        Rect {
            x: self.x.lerp(&other.x, t),
            y: self.y.lerp(&other.y, t),
            w: self.w.lerp(&other.w, t),
            h: self.h.lerp(&other.h, t),
        }
    }
}

// Now Rect is Animatable and works with Tween<Rect>, KeyframeTrack<Rect>, etc.
```

---

## `Animatable`

Blanket trait — automatically implemented for all `Interpolate + Clone + 'static` types.

```rust
pub trait Animatable: Interpolate + Clone + 'static {}
impl<T: Interpolate + Clone + 'static> Animatable for T {}
```

You never implement this manually. Just implement `Interpolate` and derive `Clone`.

---

## `Update`

The universal animation tick trait. Every animation type in spanda implements this.

```rust
pub trait Update {
    /// Step the animation forward by `dt` seconds.
    /// Returns `true` while running, `false` once completed.
    fn update(&mut self, dt: f32) -> bool;
}

// Blanket impl for boxed trait objects:
impl<T: Update + ?Sized> Update for Box<T> { ... }
```

### Types implementing `Update`

| Type | Module |
|------|--------|
| `Tween<T>` | `spanda::tween` |
| `KeyframeTrack<T>` | `spanda::keyframe` |
| `Timeline` | `spanda::timeline` |
| `Spring` | `spanda::spring` |
| `SpringN<T>` | `spanda::spring` |
| `MorphPath` | `spanda::morph` |
| `Inertia` | `spanda::inertia` |
| `InertiaN<T>` | `spanda::inertia` |
| `MotionPathTween<T>` | `spanda::path` |
| `FlipAnimation` | `spanda::integrations::flip` |
| `Box<dyn Update>` | (blanket impl) |

Because every animation implements `Update`, they can all be composed:

```rust
// Add any animation to a timeline
let mut timeline = Timeline::new()
    .add("tween", tween, 0.0)
    .add("spring_wrapper", spring_tween, 0.5);

// Or drive them all from a single driver
let mut driver = AnimationDriver::new();
driver.add(tween);
driver.add(morph);
driver.tick(dt); // ticks everything
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Interpolate` | trait | `pub trait Interpolate: Sized` | 0.1.0 |
| `Interpolate::lerp` | fn | `fn lerp(&self, other: &Self, t: f32) -> Self` | 0.1.0 |
| `Animatable` | trait | `pub trait Animatable: Interpolate + Clone + 'static` | 0.1.0 |
| `Update` | trait | `pub trait Update` | 0.1.0 |
| `Update::update` | fn | `fn update(&mut self, dt: f32) -> bool` | 0.1.0 |
