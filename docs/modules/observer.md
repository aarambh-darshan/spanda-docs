# Observer

Unified pointer/touch/mouse event normalizer for the browser DOM. Provides a single consistent event stream from diverse input devices.

## Overview

`Observer` listens for mouse, touch, and pointer events on a DOM element and normalizes them into a unified event model. Instead of writing separate handlers for `mousedown`/`touchstart`/`pointerdown`, you register a single callback that receives a normalized `PointerEvent` with consistent coordinates, pressure, and device type.

Requires `features = ["wasm-dom"]`.

---

## Quick Start

```rust
use spanda::integrations::wasm_dom::Observer;
use web_sys::HtmlElement;

let element: HtmlElement = get_my_element();
let mut observer = Observer::new(&element);

observer.on_press(|event| {
    println!("Press at ({}, {})", event.x, event.y);
});

observer.on_move(|event| {
    println!("Move to ({}, {})", event.x, event.y);
});

observer.on_release(|event| {
    println!("Release at ({}, {})", event.x, event.y);
});
```

---

## Event Types

Observer normalizes browser events into three phases:

| Observer Event | Mouse | Touch | Pointer |
|---------------|-------|-------|---------|
| `on_press` | `mousedown` | `touchstart` | `pointerdown` |
| `on_move` | `mousemove` | `touchmove` | `pointermove` |
| `on_release` | `mouseup` | `touchend` | `pointerup` |

### PointerEvent struct

```rust
pub struct PointerEvent {
    pub x: f32,             // Page-relative X coordinate
    pub y: f32,             // Page-relative Y coordinate
    pub client_x: f32,      // Viewport-relative X
    pub client_y: f32,      // Viewport-relative Y
    pub pressure: f32,      // Normalised pressure (0.0-1.0, 0.5 for mouse)
    pub device: DeviceType,  // Mouse, Touch, or Pen
    pub button: u16,         // Which button (0=primary, 2=secondary)
    pub timestamp: f64,      // High-resolution timestamp in ms
}

pub enum DeviceType {
    Mouse,
    Touch,
    Pen,
}
```

---

## Creating an Observer

```rust
use spanda::integrations::wasm_dom::Observer;
use web_sys::HtmlElement;

// Observe a specific element with defaults
let observer = Observer::new(&element);

// Observe with configurable bindings
let options = ObserverOptions {
    prevent_default: true,    // Call preventDefault on touch events
    capture: false,           // Use capture phase for listeners
    passive: false,           // Allow preventDefault
    allow_clicks: true,       // Emits click events if drag distance is below tolerance
    tolerance: 5.0,           // 5px threshold for drag vs click
    lock_axis: None,          // Optionally lock to X or Y axis tracking (DragAxis enum)
};
let observer = Observer::bind_with_options(&element, options);
```

---

## Registering Callbacks

```rust
observer.on_press(|event| {
    // Called once when a press begins
    let device = match event.device {
        DeviceType::Mouse => "mouse",
        DeviceType::Touch => "touch",
        DeviceType::Pen => "pen",
    };
    log::info!("Press with {device} at ({}, {})", event.x, event.y);
});

observer.on_move(|event| {
    // Called continuously while pointer is active and moving
    update_cursor_position(event.x, event.y);
});

observer.on_release(|event| {
    // Called once when the press ends
    finalize_gesture(event.x, event.y);
});
```

---

## Using with DragState

Pair `Observer` with spanda's `DragState` for drag-and-drop with velocity tracking:

```rust
use spanda::integrations::wasm_dom::Observer;
use spanda::drag::DragState;

let mut drag = DragState::new();
let mut observer = Observer::new(&element);

observer.on_press(move |event| {
    drag.start(event.x, event.y, event.timestamp);
});

observer.on_move(move |event| {
    drag.update(event.x, event.y, event.timestamp);
    let [dx, dy] = drag.delta();
    move_element(dx, dy);
});

observer.on_release(move |event| {
    drag.end(event.x, event.y, event.timestamp);
    let [vx, vy] = drag.velocity();
    apply_inertia(vx, vy);
});
```

---

## Using with Inertia

Combine observer events with `InertiaN` for natural deceleration after a fling:

```rust
use spanda::integrations::wasm_dom::Observer;
use spanda::inertia::InertiaN;
use spanda::drag::DragState;
use spanda::traits::Update;

let mut drag = DragState::new();
let mut inertia: Option<InertiaN<[f32; 2]>> = None;

// On release, create an inertia animation from the drag velocity
observer.on_release(move |event| {
    drag.end(event.x, event.y, event.timestamp);
    let velocity = drag.velocity();

    let mut i = InertiaN::new([event.x, event.y], velocity);
    inertia = Some(i);
});
```

---

## Cleanup

`Observer` automatically removes event listeners when dropped. You can also disconnect manually:

```rust
observer.disconnect(); // Removes all event listeners

// Or let it be dropped
drop(observer); // Also removes listeners
```

---

## Touch Event Handling & Clicks

By default, `Observer` calls `preventDefault()` on touch events to prevent scrolling while dragging. This behaviour is controlled by `ObserverOptions::prevent_default`.

For passive scrolling areas where you only want to observe without interfering:

```rust
let observer = Observer::with_options(&element, ObserverOptions {
    prevent_default: false,
    passive: true,
    ..Default::default()
});
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Observer` | struct | `pub struct Observer` | 0.8.0 |
| `PointerEvent` | struct | `pub struct PointerEvent { x, y, client_x, client_y, pressure, device, button, timestamp }` | 0.8.0 |
| `DeviceType` | enum | `pub enum DeviceType { Mouse, Touch, Pen }` | 0.8.0 |
| `ObserverOptions` | struct | `pub struct ObserverOptions { prevent_default, capture, passive, allow_clicks, tolerance, lock_axis }` | 0.8.0 |
| `Observer::new` | fn | `pub fn new(element: &HtmlElement) -> Self` | 0.8.0 |
| `with_options` | fn | `pub fn with_options(element: &HtmlElement, options: ObserverOptions) -> Self` | 0.8.0 |
| `bind_with_options` | fn | `pub fn bind_with_options(element: &HtmlElement, options: ObserverOptions) -> Self` | 0.9.2 |
| `on_press` | fn | `pub fn on_press(&mut self, f: impl FnMut(PointerEvent) + 'static)` | 0.8.0 |
| `on_move` | fn | `pub fn on_move(&mut self, f: impl FnMut(PointerEvent) + 'static)` | 0.8.0 |
| `on_release` | fn | `pub fn on_release(&mut self, f: impl FnMut(PointerEvent) + 'static)` | 0.8.0 |
| `disconnect` | fn | `pub fn disconnect(&mut self)` | 0.8.0 |
