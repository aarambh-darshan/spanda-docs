# MorphPath

Shape morphing between two sets of points with automatic resampling.

## Overview

`MorphPath` interpolates between two polygons (arrays of 2D points). If the shapes have different point counts, `MorphPath` automatically resamples both to match. This enables smooth morphing between any two shapes — circle to star, square to heart, etc.

---

## Quick Start

```rust
use spanda::morph::MorphPath;
use spanda::Easing;
use spanda::traits::Update;

let square = vec![[0.0, 0.0], [100.0, 0.0], [100.0, 100.0], [0.0, 100.0]];
let diamond = vec![[50.0, -50.0], [150.0, 50.0], [50.0, 150.0], [-50.0, 50.0]];

let mut morph = MorphPath::new(square, diamond)
    .duration(1.0)
    .easing(Easing::EaseInOutCubic)
    .build();

morph.update(dt);
let points = morph.value(); // Vec<[f32; 2]> — current shape
```

### Rendering

```rust
// Draw as SVG polygon
let svg_points = points.iter()
    .map(|[x, y]| format!("{x},{y}"))
    .collect::<Vec<_>>()
    .join(" ");
// <polygon points="{svg_points}" />

// Or as canvas path
for (i, [x, y]) in points.iter().enumerate() {
    if i == 0 { ctx.move_to(*x, *y); }
    else { ctx.line_to(*x, *y); }
}
```

---

## Auto-Resampling

If `from` and `to` have different numbers of points, both are resampled to the larger count using arc-length-preserving interpolation:

```rust
use spanda::morph::resample;

let circle_4pts = vec![[0.0, 50.0], [50.0, 0.0], [100.0, 50.0], [50.0, 100.0]];
let star_5pts = vec![[50.0, 0.0], [65.0, 35.0], [100.0, 35.0], [75.0, 60.0], [85.0, 100.0]];

// Manually resample if needed
let resampled = resample(&circle_4pts, 5);
```

---

## Shape Index Matching

When morphing mismatched shapes, Spanda needs to know which point maps to which point to prevent unpleasant twisting.

```rust
use spanda::morph::ShapeIndex;

let morph = MorphPath::new(square, diamond)
    .shape_index(ShapeIndex::auto(&square, &diamond)) // Automatically finds optimal anti-twist rotation
    .duration(1.0)
    .build();
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `MorphPath` | struct | `pub struct MorphPath` | 0.8.0 |
| `MorphPathBuilder` | struct | `pub struct MorphPathBuilder` | 0.8.0 |
| `MorphPath::new` | fn | `pub fn new(from: Vec<[f32; 2]>, to: Vec<[f32; 2]>) -> MorphPathBuilder` | 0.8.0 |
| `value` | fn | `pub fn value(&self) -> Vec<[f32; 2]>` | 0.8.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.8.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.8.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.8.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.8.0 |
| `resample` | fn | `pub fn resample(points: &[[f32; 2]], count: usize) -> Vec<[f32; 2]>` | 0.8.0 |
| `ShapeIndex` | enum | `pub enum ShapeIndex { Auto, Match(usize) }` | 0.9.2 |
| `ShapeIndex::auto` | fn | `pub fn auto(from: &[[f32; 2]], to: &[[f32; 2]]) -> Self` | 0.9.2 |
| `shape_index` | fn | `pub fn shape_index(mut self, index: ShapeIndex) -> Self` | 0.9.2 |
