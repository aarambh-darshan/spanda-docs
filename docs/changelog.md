# Changelog

All notable changes to spanda are documented here. Each release lists new features, improvements, and breaking changes.

---

## 0.9.2 (Latest)

### Added

- **Tween Enhancements**:
  - `Tween::set()` — immediately set a value without animation (GSAP `gsap.set()` equivalent)
  - `on_repeat()` callback — fires each time a looping tween repeats
  - `on_reverse_complete()` callback — fires when ping-pong tweens reverse

- **Timeline Enhancements**:
  - `Timeline::call()` — insert callback functions at specific points in timeline
  - `Timeline::add_pause()` — insert pause points in timeline sequence
  - `total_duration()` / `total_progress()` — query overall timeline metrics
  - `get_entries_by_label()` — retrieve timeline entries by label name

- **ScrollDriver Enhancements**:
  - `on_enter`, `on_leave`, `on_enter_back`, `on_leave_back` callbacks — scroll position event hooks
  - `snap_points` — define snap positions for scroll-linked animations
  - `nearest_snap_point()` — find closest snap point to current scroll position

- **DragState Enhancements**:
  - `on_drag_start`, `on_drag_end`, `on_click`, `on_throw_update` callbacks
  - `snap_on_release` — automatic snapping when drag ends
  - Click vs drag detection via `click_threshold`

- **Color Parsing** (`colour` module, `palette` feature):
  - `parse_hex()` — parse hex color strings (#RGB, #RGBA, #RRGGBB, #RRGGBBAA)
  - `parse_named()` — parse CSS named colors (red, blue, transparent, etc.)
  - `parse_color()` — auto-detect and parse either format

- **MotionPath Enhancements**:
  - `get_relative_position()` — find progress along path for any world point
  - `closest_point()` — find nearest point on path with distance

- **MorphPath Enhancements**:
  - `ShapeIndex` enum — control point correspondence during shape morphing
  - `ShapeIndex::auto()` — automatic rotation optimization for smoother morphs
  - `shape_index()` builder method

- **Observer Enhancements** (`wasm-dom` feature):
  - `ObserverOptions` — tolerance, preventDefault, allowClicks, capture, lockAxis
  - `bind_with_options()` — configurable event observation

- **SplitText Enhancements**:
  - `SplitTextOptions` — word_delimiter, chars_class, words_class, lines_class
  - `from_str_with_options()` — split with custom configuration
  - `rebuild()` — re-split with new options

- **FLIP Animation Callbacks**:
  - `on_enter`, `on_leave`, `on_complete` callbacks for FlipAnimation

### Fixed & Optimized (v0.9.2 Stabilization)

- **Tween / Timeline API Polish**:
  - Fixed `PingPong` directionality test logic (refactored to use `forward` flag instead of swapping `start`/`end` fields, avoiding history mutation).
  - Fixed `Timeline::add` positioning logic for 0-duration tweens via new `add_with_duration` method.
  - Re-typed `KeyframeTrack::value()` and `value_at()` to return `Option<T>` instead of panicking on empty tracks.

- **Optimizations & Refactors**:
  - Optimized `SpringN` to cache `target_components`, completely avoiding per-frame `Vec` allocation in the `Update` trait's hot path.
  - Refactored `Easing::Custom`'s `PartialEq` implementation to always gracefully return `false`, mitigating cross-compilation function pointer identity issues.
  - Expanded `Easing::all_named()` to include 7 representative parameterized variants, and introduced `Easing::all_classic()` for the 31 classic names.
  - Stripped redundant `std::vec::Vec` and extra feature-gated `no_std` imports across the codebase.
  - Inserted missing `#[derive(Debug)]` on Bevy integration types (`SpandaPlugin`, `TweenCompleted`, `SpringSettled`).
  - Implemented `#[inline]` markings on fast-path functions (`progress()`, `is_complete()`, `apply()`) to boost runtime performance.
  - Updated to use **Rust 2024 edition** and bumped `rust-version` to `1.85`.

### Dependencies

- Updated **Bevy** from `0.13` to `0.18.1` (migrated to the new queue-based `Message` API).

---

## 0.9.1

### Fixed
- Added missing `HtmlCollection` feature to `web-sys` dependency
  (required for `wasm-dom` plugin DOM traversal)

## v0.9.0

Hardware-acceleration and layout release. Massively parallel GPU batch animation, automatic FLIP-style layout transitions, and platform-agnostic gesture recognition.

### New Features

- **GPU Compute Shaders** (requires `features = ["gpu"]`):
  - `GpuAnimationBatch` -- batch evaluate thousands of `f32` tweens on the GPU via `wgpu`
  - `GpuContext` -- shared device and queue abstraction
  - Automatic CPU fallback with `new_auto()` when no GPU adapter is available
  - WGSL compute shader mapping 10 core easing functions

- **Layout Animation**:
  - `LayoutAnimator` -- automatic FLIP-style transitions by tracking DOM element bounding rects
  - `Rect` -- captured element geometry
  - `SharedElementTransition` -- cross-view hero animations
  - DOM binding via `wasm-dom` feature

- **Gesture Recognition**:
  - `GestureRecognizer` -- platform-agnostic detection via unified `PointerData`
  - `Gesture` variants: `Tap`, `LongPress`, `Swipe`, `Pinch`, `Rotate`
  - `GestureConfig` -- configurable detection thresholds
  - Multi-touch handling and simultaneous pinch/rotate detection

---

## v0.8.0

Major feature release bringing GSAP-class capabilities to spanda: advanced easings, SVG animation, physics plugins, and DOM integration.

### New Features

- **Advanced easings** -- five new parameterized easing curves:
  - `RoughEase { strength, points, seed }` -- deterministic noise for organic, hand-drawn effects
  - `SlowMo { ratio, power, yoyo_mode }` -- slow-fast-slow piecewise curve with configurable plateau
  - `ExpoScale { start_scale, end_scale }` -- exponential perceptual correction for zoom, volume, frequency
  - `Wiggle { frequency, amplitude }` -- sinusoidal oscillation for jitter, shake, and vibration
  - `CustomBounce { strength, squash }` -- parabolic bounce arcs with configurable energy and squash deformation

- **DrawSVG** -- stroke-drawing animation helpers:
  - `draw_on(path_length)` -- animate stroke-dashoffset from full to zero (draw on)
  - `draw_on_reverse(path_length)` -- animate stroke-dashoffset from zero to full (erase)

- **MorphPath** -- shape morphing between two polygons:
  - Automatic point count resampling via arc-length-preserving interpolation
  - Builder pattern with duration, easing, looping support
  - `resample(points, count)` utility function

- **Inertia + InertiaN\<T\>** -- velocity-based deceleration physics:
  - Exponential decay model with frame-rate independence
  - Three presets: `default_flick()`, `heavy()`, `snappy()`
  - `kick(velocity)` for impulse restarts
  - Multi-dimensional support via `InertiaN<T: SpringAnimatable>`

- **DragState** -- pure-math drag tracking with velocity EMA:
  - Bounds, axis lock, and grid snap constraints
  - `on_pointer_up()` returns `InertiaN<[f32; 2]>` for throw physics

- **WASM-DOM plugins** (requires `features = ["wasm-dom"]`):
  - `Observer` -- unified pointer/touch/mouse event normalizer
  - `FlipState` / `FlipAnimation` -- First-Last-Invert-Play layout animations
  - `SplitText` -- character/word splitting with staggered timeline generation
  - `ScrollSmoother` -- spring-physics smooth scrolling
  - `Draggable` -- DOM-bound drag with pointer capture

- **New `wasm-dom` feature flag** -- gates all DOM-dependent APIs separately from core WASM support

---

## v0.7.0

Colour interpolation release. Perceptually uniform colour animation via the `palette` crate.

### New Features

- **Colour space wrappers** for perceptually correct interpolation:
  - `InLab(Srgba)` -- interpolate in CIE L\*a\*b\* space
  - `InOklch(Srgba)` -- interpolate in OKLCh space with shortest-arc hue
  - `InLinear(Srgba)` -- interpolate in linear sRGB (physically correct blending)

- **`Interpolate` implementations** for 9 `palette` colour types: `Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `Oklch`, `Oklcha`, `Hsla`

- **`SpringAnimatable` implementations** for all palette colour types -- spring-animated colours

- **Convenience functions**: `lerp_in_lab`, `lerp_in_oklch`, `lerp_in_linear` for one-off colour blending without wrappers

- Shortest-arc hue interpolation for hue-based colour types (Oklch, Hsla)

---

## v0.6.0

WASM and web polish release. Enhanced `RafDriver` and framework integration guides.

### New Features

- **RafDriver enhancements**:
  - `pause()` / `resume()` for animation lifecycle control
  - `set_time_scale(scale)` for global speed adjustment
  - `on_visibility_change(hidden)` to handle tab backgrounding without dt spikes
  - Delta-time capping to prevent animation jumps

- **`start_raf_loop(callback)`** -- self-scheduling `requestAnimationFrame` loop helper

- **Leptos integration guide** with working reactive signal patterns

- **Dioxus integration guide** with coroutine-based tick loop patterns

---

## v0.5.0

Generics and path system release. Multi-dimensional springs and full SVG motion path support.

### New Features

- **`SpringN<T: SpringAnimatable>`** -- generic multi-dimensional spring for 2D, 3D, 4D physics
- **`SpringAnimatable` trait** -- component array approach (`to_components` / `from_components`)
- **Full Motion Path system**:
  - `CatmullRomSpline` -- smooth curve through points with tension control
  - `PolyPath` -- smooth path through `[f32; 2]` arrays with arc-length parameterization (256-sample LUT)
  - `CompoundPath` -- multi-segment path from SVG-style commands (M/L/Q/C/Z)
- **`SvgPathParser::parse(d)`** -- zero-dependency SVG `d` attribute string parser
- **`Easing::CubicBezier(x1, y1, x2, y2)`** -- CSS `cubic-bezier()` equivalent with Newton-Raphson solver
- **`Easing::Steps(n)`** -- CSS `steps()` equivalent
- **Bevy enhancements**: `SpringSettled` event, `AnimationLabel` component

---

## v0.3.0

Scroll and motion path release. Scroll-linked animations and curve-based interpolation.

### New Features

- **`ScrollDriver` / `ScrollClock`** -- map scroll position to animation progress instead of wall time
- **Relative timeline positioning** with the `At` enum:
  - `At::Start` -- absolute start
  - `At::End` -- after all existing entries
  - `At::Label("name")` -- align with a labelled entry
  - `At::Offset(seconds)` -- offset from the last-added entry
- **`BezierPath<T>`** -- linear, quadratic, and cubic Bezier segments for any `Clone` type
- **`MotionPath<T>`** and **`MotionPathTween<T>`** -- animate values along multi-segment curves

---

## v0.2.0

Ergonomics release. Stagger utilities, tween looping, and value modifiers.

### New Features

- **Stagger utilities** -- `spanda::timeline::stagger(animations, delay)` for automatic offset calculation
- **Tween looping** -- `Loop::Once`, `Loop::Times(n)`, `Loop::Forever`, `Loop::PingPong` on individual tweens
- **Time scale control** -- `set_time_scale(scale)` on `Tween` and `Timeline`
- **Full callback system** -- `on_start`, `on_update(|value|)`, `on_complete` on `Tween`
- **Value modifiers** -- `snap_to(grid)`, `round_to(decimals)`, and custom `Fn(T) -> T` post-processors

---

## v0.1.0

Initial release. Core animation engine with Bevy and WASM integrations.

### Core

- **Traits**: `Interpolate`, `Animatable` (blanket), `Update` -- the three foundational traits
- **31 easing curves** + `Custom(fn(f32) -> f32)` variant
- **`Tween<T>`** -- interpolate any `Animatable` value with duration, easing, delay
- **`KeyframeTrack<T>`** -- multi-stop keyframe animations with per-segment easing
- **`Timeline`** -- concurrent composition with labelled entries at time offsets
- **`Sequence`** -- sequential composition (chain end-to-end)
- **`Spring`** -- 1D damped harmonic oscillator with 4 presets (gentle, wobbly, stiff, slow)
- **`Clock` trait** + implementations: `WallClock`, `ManualClock`, `MockClock`
- **`AnimationDriver`** -- manages multiple concurrent animations with auto-cleanup
- **`AnimationDriverArc`** -- thread-safe `Arc<Mutex<>>` wrapper

### Integrations

- **Bevy**: `SpandaPlugin`, `TweenCompleted` event, `spanda_tick_tween` system
- **WASM**: `RafDriver` for `requestAnimationFrame`-based animation loops

### Architecture

- `no_std` compatible core (no heap allocation required for basic types)
- Feature flags: `std` (default), `bevy`, `wasm`, `serde`
