# SvgPathParser

Parse SVG path `d=""` attribute strings into spanda `PathCommand` sequences. Supports all common SVG path commands with both absolute and relative coordinate modes.

## Overview

`SvgPathParser` converts SVG path data strings into a `Vec<PathCommand>` that can be used with `CompoundPath` for motion animation or with `MorphPath` for shape morphing. The parser handles the full range of common SVG path commands and correctly resolves relative coordinates.

---

## Quick Start

```rust
use spanda::svg_path::SvgPathParser;
use spanda::motion_path::CompoundPath;

let d = "M 10 20 L 100 200 C 50 0 100 0 150 200 Z";
let commands = SvgPathParser::parse(d);
let path = CompoundPath::new(commands);

let pos = path.position(0.5);
```

---

## Supported Commands

| SVG Command | Absolute | Relative | PathCommand Variant | Description |
|-------------|----------|----------|-------------------|-------------|
| Move to | `M x y` | `m dx dy` | `MoveTo([x, y])` | Set the current point |
| Line to | `L x y` | `l dx dy` | `LineTo([x, y])` | Straight line to point |
| Horizontal line | `H x` | `h dx` | `LineTo([x, current_y])` | Horizontal line |
| Vertical line | `V y` | `v dy` | `LineTo([current_x, y])` | Vertical line |
| Quadratic Bezier | `Q cx cy x y` | `q ...` | `QuadTo { control, end }` | Quadratic curve |
| Cubic Bezier | `C c1x c1y c2x c2y x y` | `c ...` | `CubicTo { control1, control2, end }` | Cubic curve |
| Close path | `Z` | `z` | `Close` | Line back to last `MoveTo` |

### Absolute vs. Relative

- **Uppercase** commands (`M`, `L`, `C`, etc.) use absolute coordinates.
- **Lowercase** commands (`m`, `l`, `c`, etc.) use relative offsets from the current point.

The parser resolves all relative coordinates to absolute before returning.

---

## Parsing Examples

### Simple line path

```rust
let commands = SvgPathParser::parse("M 0 0 L 100 0 L 100 100 L 0 100 Z");
// MoveTo([0,0]), LineTo([100,0]), LineTo([100,100]), LineTo([0,100]), Close
```

### Cubic Bezier curve

```rust
let commands = SvgPathParser::parse("M 0 0 C 25 50 75 50 100 0");
// MoveTo([0,0]), CubicTo { control1: [25,50], control2: [75,50], end: [100,0] }
```

### Relative coordinates

```rust
let commands = SvgPathParser::parse("M 10 10 l 50 0 l 0 50 l -50 0 z");
// MoveTo([10,10]), LineTo([60,10]), LineTo([60,60]), LineTo([10,60]), Close
```

### Compact SVG syntax (no spaces between numbers)

```rust
let commands = SvgPathParser::parse("M0,0L100,0L100,100Z");
// Comma-separated values and no-space formats are both supported
```

---

## Using with MorphPath

Parse two SVG shapes and morph between them:

```rust
use spanda::svg_path::SvgPathParser;
use spanda::morph::MorphPath;
use spanda::traits::Update;

let circle = SvgPathParser::parse("M 50 0 C 77.6 0 100 22.4 100 50 ...");
let square = SvgPathParser::parse("M 0 0 L 100 0 L 100 100 L 0 100 Z");

let mut morph = MorphPath::new(circle, square);
morph.update(dt);
let interpolated_commands = morph.value();
```

### Using with MotionPathTween

```rust
use spanda::svg_path::SvgPathParser;
use spanda::motion_path::CompoundPath;
use spanda::path::MotionPathTween;
use spanda::Easing;

let commands = SvgPathParser::parse("M 0 0 C 50 100 150 100 200 0");
let path = CompoundPath::new(commands);

let mut tween = MotionPathTween::from_compound_path(path)
    .duration(2.0)
    .easing(Easing::EaseInOutCubic);
```

---

## PathCommand Enum

The output type from the parser:

```rust
pub enum PathCommand {
    MoveTo([f32; 2]),
    LineTo([f32; 2]),
    QuadTo {
        control: [f32; 2],
        end: [f32; 2],
    },
    CubicTo {
        control1: [f32; 2],
        control2: [f32; 2],
        end: [f32; 2],
    },
    Close,
}
```

---

## Error Handling

`SvgPathParser::parse` returns an empty `Vec` for invalid input. For more control, use `try_parse`:

```rust
let result = SvgPathParser::try_parse("M 0 0 L invalid");
match result {
    Ok(commands) => { /* use commands */ }
    Err(e) => eprintln!("Parse error: {e}"),
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SvgPathParser` | struct | `pub struct SvgPathParser` | 0.5.0 |
| `parse` | fn | `pub fn parse(d: &str) -> Vec<PathCommand>` | 0.5.0 |
| `try_parse` | fn | `pub fn try_parse(d: &str) -> Result<Vec<PathCommand>, ParseError>` | 0.5.0 |
| `PathCommand` | enum | `pub enum PathCommand { MoveTo, LineTo, QuadTo, CubicTo, Close }` | 0.5.0 |
| `ParseError` | enum | `pub enum ParseError { UnexpectedToken, InvalidNumber, UnknownCommand }` | 0.5.0 |
