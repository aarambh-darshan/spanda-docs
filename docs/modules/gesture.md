# Gesture Recognition (spanda::gesture)

Higher-level interaction logic built on top of raw pointer coordination.

## Overview

The `gesture` module takes low-level input structures (like `PointerData`) and transforms them into meaningful, high-level interaction intents (like swiping, tapping, or pinching). 

Because the `GestureRecognizer` relies on the pure-math `PointerData` abstraction, it is 100% platform-agnostic and functions perfectly on Web WASM, Bevy Native, and terminal endpoints alike.

Available since **v0.9.0**.

---

## Quick Start

You can operate `GestureRecognizer` either by actively polling its return values or by registering a persistent callback via `on_gesture` (`std` feature required).

```rust
use spanda::gesture::{GestureRecognizer, Gesture, SwipeDirection};
use spanda::drag::PointerData;

let mut recognizer = GestureRecognizer::new();

// 1. Pointer Down
recognizer.on_pointer_down(PointerData { x: 100.0, y: 100.0, pressure: 0.5, pointer_id: 0 });

// 2. Movement / Time Tick (Used for Long Press detections)
recognizer.update(0.05);

// 3. Pointer Up (Resolves Tap or Swipe)
if let Some(gesture) = recognizer.on_pointer_up(PointerData { x: 400.0, y: 100.0, pressure: 0.0, pointer_id: 0 }) {
    match gesture {
        Gesture::Swipe { direction: SwipeDirection::Right, velocity, .. } => {
            println!("Swiped Right violently at {}px/s!", velocity);
        },
        Gesture::Tap { position } => println!("Tapped precisely at {:?}", position),
        _ => {}
    }
}
```

---

## Multi-touch Gestures

The recognizer automatically maintains internal state for up to two simultaneous contact points (`touch_points`). Whenever `on_pointer_move` receives coordinates for a second active finger, it processes and calculates:

* **`Pinch`**: Computes the ratio of distance between the two original touch points versus the current touch points. Generates an active floating `scale` factor (> 1.0 is Zoom In, < 1.0 Zoom Out).
* **`Rotate`**: Triggers when the two fingers significantly pivot along the chord drawn between them. Emits an accurate difference `angle` in radians.

These multi-touch events are emitted continually during `on_pointer_move` returns rather than at the end of the gesture.

---

## Configuration

Gesture physics inherently rely on thresholds to disambiguate intent. To adapt limits to different layouts and sensitivities (e.g. mobile dense screens vs low DPI desktop monitors), configure thresholds carefully:

```rust
use spanda::gesture::{GestureRecognizer, GestureConfig};

let config = GestureConfig {
    tap_max_distance: 15.0,        // Max coordinate drift tolerated for a Tap
    tap_max_duration: 0.4,         // Max lifecycle time tolerated for a Tap
    long_press_threshold: 0.5,     // Seconds required before LongPress fires
    swipe_min_velocity: 300.0,     // Velocity floor (px/sec) to count as a Swipe
    swipe_min_distance: 50.0,      // Total distance floor required for a Swipe
    pinch_min_scale_delta: 0.05,   // Minimum change in scale before firing Pinch
    rotation_min_angle: 0.1,       // Minimum radian adjustment before firing Rotate
};

let recognizer = GestureRecognizer::with_config(config);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `GestureRecognizer` | struct | `pub struct GestureRecognizer` | 0.9.0 |
| `GestureConfig` | struct | `pub struct GestureConfig { tap_max_distance: f32, ... }` | 0.9.0 |
| `Gesture` | enum | `Tap, LongPress, Swipe, Pinch, Rotate` | 0.9.0 |
| `SwipeDirection` | enum | `Up, Down, Left, Right` | 0.9.0 |
| `new` | fn | `pub fn new() -> Self` | 0.9.0 |
| `with_config` | fn | `pub fn with_config(config: GestureConfig) -> Self` | 0.9.0 |
| `on_pointer_down` | fn | `pub fn on_pointer_down(&mut self, data: PointerData)` | 0.9.0 |
| `on_pointer_move` | fn | `pub fn on_pointer_move(&mut self, data: PointerData) -> Option<Gesture>` | 0.9.0 |
| `on_pointer_up` | fn | `pub fn on_pointer_up(&mut self, data: PointerData) -> Option<Gesture>` | 0.9.0 |
| `update` | fn | `pub fn update(&mut self, dt: f32) -> Option<Gesture>` | 0.9.0 |
| `on_gesture` | fn | `pub fn on_gesture<F: FnMut(Gesture)>(&mut self, f: F)` (`std`) | 0.9.0 |
| `cancel` | fn | `pub fn cancel(&mut self)` | 0.9.0 |
