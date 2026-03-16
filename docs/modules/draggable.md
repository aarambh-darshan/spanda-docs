# Draggable

DOM-bound dragging with pointer event handling. Wraps `DragState` for direct use on HTML elements.

## Overview

`Draggable` attaches pointer event listeners to a DOM element, feeds events into an internal `DragState`, and handles all the plumbing. When the user releases, you get an `InertiaN` for momentum-based throw physics.

Requires `features = ["wasm-dom"]`.

---

## Quick Start

```rust
use spanda::integrations::draggable::Draggable;

let element = document.get_element_by_id("card").unwrap();

// Make it draggable
let draggable = Draggable::bind(&element);

// Check state
let pos = draggable.position();       // [f32; 2]
let dragging = draggable.is_dragging(); // bool

// With constraints
use spanda::drag::DragConstraints;
let draggable = Draggable::bind_with_constraints(&element, DragConstraints {
    bounds: Some([0.0, 0.0, 800.0, 600.0]),
    axis_lock: None,
    snap_to_grid: None,
});

// Remove when done
draggable.unbind();
```

---

## How it works

1. `bind(&element)` attaches `pointerdown`, `pointermove`, `pointerup` listeners
2. Events are normalised and fed into an internal `DragState`
3. The element receives `setPointerCapture` for reliable tracking
4. `unbind()` removes all event listeners and cleans up

---

## vs `DragState`

| | `DragState` | `Draggable` |
|---|---|---|
| DOM dependency | None | Requires `wasm-dom` |
| Event handling | Manual (you call methods) | Automatic (listens on element) |
| Use case | Any framework, custom events | Direct DOM manipulation |

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Draggable` | struct | `pub struct Draggable` | 0.8.0 |
| `Draggable::bind` | fn | `pub fn bind(element: &Element) -> Self` | 0.8.0 |
| `bind_with_constraints` | fn | `pub fn bind_with_constraints(element: &Element, constraints: DragConstraints) -> Self` | 0.8.0 |
| `state` | fn | `pub fn state(&self) -> DragState` | 0.8.0 |
| `position` | fn | `pub fn position(&self) -> [f32; 2]` | 0.8.0 |
| `is_dragging` | fn | `pub fn is_dragging(&self) -> bool` | 0.8.0 |
| `unbind` | fn | `pub fn unbind(self)` | 0.8.0 |
