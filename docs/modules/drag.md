# DragState

Pure-math drag tracking with velocity EMA (Exponential Moving Average). Tracks pointer events, computes velocity, and on release produces an `InertiaN` for throw physics.

## Overview

`DragState` is a framework-agnostic drag tracker. Feed it pointer coordinates and delta time, and it computes smoothed velocity, applies constraints (bounds, axis lock, grid snap), and on release returns an `InertiaN<[f32; 2]>` for momentum-based movement.

---

## Quick Start

```rust
use spanda::drag::{DragState, DragConstraints, DragAxis};
use spanda::traits::Update;

let mut drag = DragState::new()
    .with_constraints(DragConstraints {
        bounds: Some([0.0, 0.0, 500.0, 500.0]),  // [min_x, min_y, max_x, max_y]
        axis_lock: None,
        snap_to_grid: Some([50.0, 50.0]),         // snap to 50px grid
    });

// On pointer down
drag.on_pointer_down(100.0, 200.0);

// On pointer move (each frame)
drag.on_pointer_move(120.0, 195.0, dt);

// On pointer up — returns InertiaN for momentum
let mut inertia = drag.on_pointer_up();

// Continue with throw physics
while !inertia.is_settled() {
    inertia.update(dt);
    let [x, y] = inertia.position();
}
```

---

## Constraints

```rust
pub struct DragConstraints {
    /// [min_x, min_y, max_x, max_y]. None = unconstrained.
    pub bounds: Option<[f32; 4]>,
    /// Lock to a single axis.
    pub axis_lock: Option<DragAxis>,
    /// Snap to grid. [grid_x, grid_y].
    pub snap_to_grid: Option<[f32; 2]>,
}
```

### Axis locking

```rust
// Horizontal only
let drag = DragState::new().with_constraints(DragConstraints {
    axis_lock: Some(DragAxis::X),
    ..Default::default()
});
```

---

## PointerData

Unified pointer data for normalising mouse, touch, and pointer events:

```rust
pub struct PointerData {
    pub x: f32,           // Client X
    pub y: f32,           // Client Y
    pub pressure: f32,    // 0.0–1.0 (0.5 for mouse)
    pub pointer_id: i32,  // 0 for mouse, touch ID for touch
}
```

---

## Workflow

1. `on_pointer_down(x, y)` — begin tracking
2. `on_pointer_move(x, y, dt)` — each frame while dragging (updates velocity EMA)
3. `on_pointer_up()` → `InertiaN<[f32; 2]>` — returns momentum for throw physics
4. Update the returned `InertiaN` each frame until settled

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `DragState` | struct | `pub struct DragState` | 0.8.0 |
| `DragConstraints` | struct | `pub struct DragConstraints { bounds, axis_lock, snap_to_grid }` | 0.8.0 |
| `DragAxis` | enum | `pub enum DragAxis { X, Y }` | 0.8.0 |
| `PointerData` | struct | `pub struct PointerData { x, y, pressure, pointer_id }` | 0.8.0 |
| `DragState::new` | fn | `pub fn new() -> Self` | 0.8.0 |
| `with_constraints` | fn | `pub fn with_constraints(self, constraints: DragConstraints) -> Self` | 0.8.0 |
| `with_position` | fn | `pub fn with_position(self, position: [f32; 2]) -> Self` | 0.8.0 |
| `on_pointer_down` | fn | `pub fn on_pointer_down(&mut self, x: f32, y: f32)` | 0.8.0 |
| `on_pointer_move` | fn | `pub fn on_pointer_move(&mut self, x: f32, y: f32, dt: f32)` | 0.8.0 |
| `on_pointer_up` | fn | `pub fn on_pointer_up(&mut self) -> InertiaN<[f32; 2]>` | 0.8.0 |
| `position` | fn | `pub fn position(&self) -> [f32; 2]` | 0.8.0 |
| `velocity` | fn | `pub fn velocity(&self) -> [f32; 2]` | 0.8.0 |
| `is_dragging` | fn | `pub fn is_dragging(&self) -> bool` | 0.8.0 |
