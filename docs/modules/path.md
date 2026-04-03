# Motion Paths

Animate objects along complex curves. Bezier paths, Catmull-Rom splines, SVG path parsing, arc-length parameterization, and auto-rotation.

## Overview

spanda provides three levels of motion paths:

1. **`MotionPath<T>`** — generic multi-segment Bezier path for any `Interpolate` type
2. **`PolyPath`** — smooth Catmull-Rom spline through 2D points with arc-length LUT
3. **`CompoundPath`** — 2D path from SVG-style commands (M, L, Q, C, Z)

All paths support arc-length parameterization for constant-speed motion and tangent computation for auto-rotation.

---

## Quick Start

### Smooth path through points

```rust
use spanda::motion_path::PolyPath;

let path = PolyPath::from_points(vec![
    [0.0, 0.0], [100.0, 50.0], [200.0, 0.0], [300.0, 100.0]
]);

let pos = path.position(0.5);     // [f32; 2] at 50% along the path
let angle = path.rotation_deg(0.5); // Auto-rotate angle in degrees
```

### From SVG path string

```rust
use spanda::svg_path::SvgPathParser;
use spanda::motion_path::CompoundPath;

let commands = SvgPathParser::parse("M 0 0 C 50 100 100 100 150 0 L 200 0");
let path = CompoundPath::new(commands)
    .start_offset(0.1)   // begin at 10% of path
    .end_offset(0.9);     // end at 90%

let pos = path.position(0.5);
let tangent = path.tangent(0.5);
```

### Generic Bezier path

```rust
use spanda::path::{MotionPath, MotionPathTween, BezierPath};
use spanda::{Easing};
use spanda::traits::Update;

let mut tween = MotionPathTween::new(
    MotionPath::new()
        .cubic([0.0, 0.0], [50.0, 100.0], [100.0, 100.0], [150.0, 0.0])
        .line([150.0, 0.0], [200.0, 0.0])
)
.duration(2.0)
.easing(Easing::EaseInOutCubic);

tween.update(dt);
let [x, y] = tween.value();
```

### Proximity & Projection

You can project world coordinates onto the path to find the closest point and the relative progress:

```rust
// Find nearest coordinate matching the point
let (closest_x, closest_y) = path.closest_point([250.0, 150.0]);

// Find the proportional index map (0.0 to 1.0) for the coordinate
let progress = path.get_relative_position([250.0, 150.0]);
```

---

## PolyPath (Catmull-Rom)

Smooth path through control points. Uses Catmull-Rom → cubic Bezier conversion internally.

```rust
// Custom tension (curviness). 0=straight, 0.5=standard, >1=exaggerated
let path = PolyPath::from_points_with_tension(points, 0.8);

// Partial traversal
let path = PolyPath::from_points(points)
    .start_offset(0.2)
    .end_offset(0.8)
    .rotation_offset(90.0);  // Add 90° to auto-rotation
```

---

## SVG Path Parser

Converts SVG `d` attribute strings to `PathCommand`s:

```rust
let commands = SvgPathParser::parse("M 10 20 L 100 200 C 50 0 100 0 150 200 Z");
```

Supports: `M/m`, `L/l`, `H/h`, `V/v`, `Q/q`, `C/c`, `Z/z`. Lowercase = relative coordinates.

---

## `PathCommand`

```rust
pub enum PathCommand {
    MoveTo([f32; 2]),
    LineTo([f32; 2]),
    QuadTo { control: [f32; 2], end: [f32; 2] },
    CubicTo { control1: [f32; 2], control2: [f32; 2], end: [f32; 2] },
    Close,
}
```

---

## `BezierPath<T>`

Single Bezier segment — linear, quadratic, or cubic:

```rust
pub enum BezierPath<T: Clone> {
    Linear { start: T, end: T },
    Quadratic { start: T, control: T, end: T },
    Cubic { start: T, control1: T, control2: T, end: T },
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `PolyPath` | struct | `pub struct PolyPath` | 0.5.0 |
| `CompoundPath` | struct | `pub struct CompoundPath` | 0.5.0 |
| `PathCommand` | enum | `pub enum PathCommand { MoveTo, LineTo, QuadTo, CubicTo, Close }` | 0.5.0 |
| `SvgPathParser` | struct | `pub struct SvgPathParser` | 0.5.0 |
| `SvgPathParser::parse` | fn | `pub fn parse(d: &str) -> Vec<PathCommand>` | 0.5.0 |
| `PolyPath::from_points` | fn | `pub fn from_points(points: Vec<[f32; 2]>) -> Self` | 0.5.0 |
| `from_points_with_tension` | fn | `pub fn from_points_with_tension(points: Vec<[f32; 2]>, tension: f32) -> Self` | 0.5.0 |
| `position` | fn | `pub fn position(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `tangent` | fn | `pub fn tangent(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `rotation` | fn | `pub fn rotation(&self, u: f32) -> f32` | 0.5.0 |
| `rotation_deg` | fn | `pub fn rotation_deg(&self, u: f32) -> f32` | 0.5.0 |
| `arc_length` | fn | `pub fn arc_length(&self) -> f32` | 0.5.0 |
| `get_relative_position` | fn | `pub fn get_relative_position(&self, point: [f32; 2]) -> f32` | 0.9.2 |
| `closest_point` | fn | `pub fn closest_point(&self, point: [f32; 2]) -> (f32, f32)` | 0.9.2 |
| `MotionPath<T>` | struct | `pub struct MotionPath<T: Clone>` | 0.3.0 |
| `MotionPathTween<T>` | struct | `pub struct MotionPathTween<T: Interpolate + Clone>` | 0.3.0 |
| `BezierPath<T>` | enum | `pub enum BezierPath<T: Clone> { Linear, Quadratic, Cubic }` | 0.3.0 |
| `PathEvaluate<T>` | trait | `pub trait PathEvaluate<T> { fn evaluate(&self, t: f32) -> T; }` | 0.3.0 |
| `CatmullRomSpline` | struct | `pub struct CatmullRomSpline` | 0.5.0 |
| `tangent_angle` | fn | `pub fn tangent_angle(tangent: [f32; 2]) -> f32` | 0.5.0 |
| `tangent_angle_deg` | fn | `pub fn tangent_angle_deg(tangent: [f32; 2]) -> f32` | 0.5.0 |
