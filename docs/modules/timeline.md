# Timeline & Sequence

Compose concurrent and sequential animations. Timeline runs animations at arbitrary offsets; Sequence chains them end-to-end.

## Overview

`Timeline` is a concurrent composition — each animation starts at a specified offset. `Sequence` is sequential — each animation starts when the previous one ends. Both support looping, playback control, and time scaling.

---

## Timeline

### Quick Start

```rust
use spanda::timeline::{Timeline, At};
use spanda::{Tween, Easing, Loop};
use spanda::traits::Update;

let mut tl = Timeline::new()
    .add("fade", Tween::new(0.0_f32, 1.0).duration(0.5).build(), 0.0)
    .add("slide", Tween::new(0.0_f32, 200.0).duration(0.8).easing(Easing::EaseOutCubic).build(), 0.3)
    .looping(Loop::Once);

tl.play();

// In your loop
tl.update(dt);
```

### Relative positioning with `At`

```rust
// Place at the start
tl.add_at("entry", anim, 0.5, At::Start);

// Place after all existing entries
tl.add_at("exit", anim, 0.3, At::End);

// Place at the same time as a labelled entry
tl.add_at("highlight", anim, 0.2, At::Label("fade"));

// Offset from the end of the last-added entry (negative = overlap)
tl.add_at("overlap", anim, 0.4, At::Offset(-0.1));
```

### Playback control

```rust
tl.play();
tl.pause();
tl.resume();
tl.seek(0.5);              // Jump to 0.5 seconds
tl.reset();
tl.set_time_scale(2.0);    // Double speed
```

### Callbacks (std only)

```rust
tl.on_finish(|| println!("Timeline complete!"));
```

---

## Sequence

Chain animations end-to-end:

```rust
use spanda::timeline::Sequence;
use spanda::Tween;

let tl = Sequence::new()
    .then(Tween::new(0.0_f32, 100.0).duration(0.5).build(), 0.5)
    .gap(0.2)  // pause for 0.2 seconds
    .then(Tween::new(100.0_f32, 0.0).duration(0.3).build(), 0.3)
    .looping(Loop::Forever)
    .build();  // → Timeline
```

---

## Stagger

Create staggered animations (GSAP-style):

```rust
use spanda::timeline::stagger;

let tweens: Vec<(_, f32)> = (0..10).map(|i| {
    let t = Tween::new(0.0_f32, 1.0).duration(0.3).build();
    (t, 0.3) // (animation, duration)
}).collect();

let tl = stagger(tweens, 0.05); // 50ms between each start
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Timeline` | struct | `pub struct Timeline` | 0.1.0 |
| `Sequence` | struct | `pub struct Sequence` | 0.1.0 |
| `TimelineState` | enum | `pub enum TimelineState { Idle, Playing, Paused, Completed }` | 0.1.0 |
| `At` | enum | `pub enum At<'a> { Start, End, Label(&'a str), Offset(f32) }` | 0.3.0 |
| `Timeline::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(self, label: &str, animation: A, start_at: f32) -> Self` | 0.1.0 |
| `add_at` | fn | `pub fn add_at<A: Update + 'static>(&mut self, label: &str, animation: A, duration: f32, at: At<'_>)` | 0.3.0 |
| `play` | fn | `pub fn play(&mut self)` | 0.1.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.1.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.1.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
| `duration` | fn | `pub fn duration(&self) -> f32` | 0.1.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.1.0 |
| `state` | fn | `pub fn state(&self) -> &TimelineState` | 0.1.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.1.0 |
| `on_finish` | fn | `pub fn on_finish<F: FnMut() + 'static>(&mut self, callback: F)` | 0.1.0 |
| `Sequence::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `then` | fn | `pub fn then<A: Update + 'static>(self, animation: A, duration: f32) -> Self` | 0.1.0 |
| `gap` | fn | `pub fn gap(self, seconds: f32) -> Self` | 0.1.0 |
| `build` | fn | `pub fn build(self) -> Timeline` | 0.1.0 |
| `stagger` | fn | `pub fn stagger<A: Update + 'static>(animations: Vec<(A, f32)>, stagger_delay: f32) -> Timeline` | 0.2.0 |
