# PolyPath & CompoundPath

Smooth 2D paths for motion animation. `PolyPath` creates Catmull-Rom splines through control points with arc-length parameterization. `CompoundPath` builds paths from SVG-style commands.

## Overview

Both path types provide:
- **Position sampling** -- get `[f32; 2]` at any progress `u` in `[0.0, 1.0]`
- **Tangent computation** -- direction vector at any point
- **Auto-rotation** -- heading angle for orienting objects along the path
- **Arc-length parameterization** -- constant-speed traversal via a precomputed lookup table (LUT)
- **Offset control** -- start and end at fractional positions along the path

---

## PolyPath (Catmull-Rom Spline)

`PolyPath` takes a set of control points and generates a smooth Catmull-Rom spline. The curve passes through every point (unlike Bezier, where control points pull the curve without touching it).

### Creating a PolyPath

```rust
use spanda::motion_path::PolyPath;

// Smooth curve through four points
let path = PolyPath::from_points(vec![
    [0.0, 0.0],
    [100.0, 50.0],
    [200.0, 0.0],
    [300.0, 100.0],
]);
```

### Sampling position and rotation

```rust
let pos = path.position(0.5);       // [f32; 2] at the midpoint
let tangent = path.tangent(0.5);     // Direction vector at midpoint
let angle = path.rotation(0.5);      // Heading angle in radians
let angle_deg = path.rotation_deg(0.5); // Heading angle in degrees
let length = path.arc_length();      // Total path length in units
```

### Custom tension

Tension controls curviness. `0.0` is straight segments, `0.5` is standard Catmull-Rom, values above `1.0` produce exaggerated curves:

```rust
let path = PolyPath::from_points_with_tension(
    vec![[0.0, 0.0], [100.0, 50.0], [200.0, 0.0]],
    0.8, // Higher tension = tighter curve
);
```

### Partial traversal

Restrict motion to a sub-section of the path:

```rust
let path = PolyPath::from_points(points)
    .start_offset(0.2)     // Begin at 20% of the path
    .end_offset(0.8)        // End at 80% of the path
    .rotation_offset(90.0); // Add 90 degrees to auto-rotation
```

---

## Arc-Length LUT

Both `PolyPath` and `CompoundPath` build an internal lookup table (LUT) mapping uniform `u` values to actual curve parameters. Without this, a naive `t` parameter would produce uneven speed -- fast on straight sections, slow on curves.

The LUT is built automatically on construction. Default resolution is 256 samples, which is sufficient for smooth motion at 60 fps. The `position(u)` method performs a binary search on the LUT for O(log n) lookups.

---

## CompoundPath (SVG-Style Commands)

`CompoundPath` builds a path from a sequence of `PathCommand` values, matching SVG path semantics:

```rust
use spanda::motion_path::CompoundPath;
use spanda::path::PathCommand;

let path = CompoundPath::new(vec![
    PathCommand::MoveTo([0.0, 0.0]),
    PathCommand::CubicTo {
        control1: [50.0, 100.0],
        control2: [100.0, 100.0],
        end: [150.0, 0.0],
    },
    PathCommand::LineTo([200.0, 0.0]),
]);

let pos = path.position(0.5);
let tangent = path.tangent(0.5);
```

### From SVG path string

Combine with `SvgPathParser` to load paths from SVG `d` attributes:

```rust
use spanda::svg_path::SvgPathParser;
use spanda::motion_path::CompoundPath;

let commands = SvgPathParser::parse("M 0 0 C 50 100 100 100 150 0 L 200 0");
let path = CompoundPath::new(commands);
```

### Offset control

```rust
let path = CompoundPath::new(commands)
    .start_offset(0.1)   // Skip the first 10%
    .end_offset(0.9);     // Stop at 90%
```

---

## Animating Along a Path

Use `MotionPathTween` to drive an object along any path with easing:

```rust
use spanda::path::MotionPathTween;
use spanda::motion_path::PolyPath;
use spanda::Easing;
use spanda::traits::Update;

let path = PolyPath::from_points(vec![
    [0.0, 0.0], [100.0, 50.0], [200.0, 0.0], [300.0, 100.0]
]);

let mut tween = MotionPathTween::from_polypath(path)
    .duration(2.0)
    .easing(Easing::EaseInOutCubic);

tween.update(dt);
let [x, y] = tween.value();
let rotation = tween.rotation_deg();
```

---

## CatmullRomSpline

The underlying spline implementation used by `PolyPath`. You can use it directly for advanced use cases:

```rust
use spanda::motion_path::CatmullRomSpline;

let spline = CatmullRomSpline::new(
    vec![[0.0, 0.0], [100.0, 50.0], [200.0, 0.0]],
    0.5, // tension
);

let point = spline.evaluate(0.5);
let tangent = spline.tangent(0.5);
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `PolyPath` | struct | `pub struct PolyPath` | 0.5.0 |
| `CompoundPath` | struct | `pub struct CompoundPath` | 0.5.0 |
| `CatmullRomSpline` | struct | `pub struct CatmullRomSpline` | 0.5.0 |
| `PolyPath::from_points` | fn | `pub fn from_points(points: Vec<[f32; 2]>) -> Self` | 0.5.0 |
| `from_points_with_tension` | fn | `pub fn from_points_with_tension(points: Vec<[f32; 2]>, tension: f32) -> Self` | 0.5.0 |
| `position` | fn | `pub fn position(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `tangent` | fn | `pub fn tangent(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `rotation` | fn | `pub fn rotation(&self, u: f32) -> f32` | 0.5.0 |
| `rotation_deg` | fn | `pub fn rotation_deg(&self, u: f32) -> f32` | 0.5.0 |
| `arc_length` | fn | `pub fn arc_length(&self) -> f32` | 0.5.0 |
| `start_offset` | fn | `pub fn start_offset(self, offset: f32) -> Self` | 0.5.0 |
| `end_offset` | fn | `pub fn end_offset(self, offset: f32) -> Self` | 0.5.0 |
| `rotation_offset` | fn | `pub fn rotation_offset(self, degrees: f32) -> Self` | 0.5.0 |
| `CompoundPath::new` | fn | `pub fn new(commands: Vec<PathCommand>) -> Self` | 0.5.0 |
