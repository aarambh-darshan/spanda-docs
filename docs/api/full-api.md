# Full API Reference

Complete listing of all public types, traits, functions, and methods in spanda v0.9.2, organized by module.

---

## Core Traits (`spanda::traits`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Interpolate` | trait | `pub trait Interpolate: Sized` | 0.1.0 |
| `Interpolate::lerp` | fn | `fn lerp(&self, other: &Self, t: f32) -> Self` | 0.1.0 |
| `Animatable` | trait | `pub trait Animatable: Interpolate + Clone + 'static` | 0.1.0 |
| `Update` | trait | `pub trait Update` | 0.1.0 |
| `Update::update` | fn | `fn update(&mut self, dt: f32) -> bool` | 0.1.0 |

### Built-in `Interpolate` implementations

| Type | Behaviour |
|------|-----------|
| `f32` | Standard linear interpolation |
| `f64` | Standard linear interpolation |
| `i32` | Interpolates as f32, rounds to nearest integer |
| `[f32; 2]` | Per-component lerp (2D vector) |
| `[f32; 3]` | Per-component lerp (3D vector / RGB) |
| `[f32; 4]` | Per-component lerp (4D vector / RGBA) |

---

## Tween (`spanda::tween`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Tween<T>` | struct | `pub struct Tween<T: Animatable>` | 0.1.0 |
| `TweenBuilder<T>` | struct | `pub struct TweenBuilder<T: Animatable>` | 0.1.0 |
| `TweenState` | enum | `Waiting, Running, Completed, Paused` | 0.1.0 |
| `Loop` | enum | `Once, Times(u32), Forever, PingPong` | 0.1.0 |
| `Tween::new` | fn | `pub fn new(start: T, end: T) -> TweenBuilder<T>` | 0.1.0 |
| `Tween::from_to` | fn | `pub fn from_to(from: T, to: T) -> TweenBuilder<T>` | 0.1.0 |
| `TweenBuilder::duration` | fn | `pub fn duration(self, secs: f32) -> Self` | 0.1.0 |
| `TweenBuilder::easing` | fn | `pub fn easing(self, easing: Easing) -> Self` | 0.1.0 |
| `TweenBuilder::delay` | fn | `pub fn delay(self, secs: f32) -> Self` | 0.1.0 |
| `TweenBuilder::time_scale` | fn | `pub fn time_scale(self, scale: f32) -> Self` | 0.1.0 |
| `TweenBuilder::looping` | fn | `pub fn looping(self, mode: Loop) -> Self` | 0.1.0 |
| `TweenBuilder::build` | fn | `pub fn build(self) -> Tween<T>` | 0.1.0 |
| `value` | fn | `pub fn value(&self) -> T` | 0.1.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.1.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.1.0 |
| `state` | fn | `pub fn state(&self) -> &TweenState` | 0.1.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.1.0 |
| `reverse` | fn | `pub fn reverse(&mut self)` | 0.1.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.1.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.1.0 |
| `on_start` | fn | `pub fn on_start<F: FnMut() + 'static>(&mut self, f: F)` | 0.1.0 |
| `on_update` | fn | `pub fn on_update<F: FnMut(T) + 'static>(&mut self, f: F)` | 0.1.0 |
| `on_complete` | fn | `pub fn on_complete<F: FnMut() + 'static>(&mut self, f: F)` | 0.1.0 |
| `on_repeat` | fn | `pub fn on_repeat<F: FnMut(u32) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_reverse_complete` | fn | `pub fn on_reverse_complete<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `set` | fn | `pub fn set(value: T) -> Tween<T>` | 0.9.2 |
| `set_modifier` | fn | `pub fn set_modifier<F: Fn(T) -> T + 'static>(&mut self, f: F)` | 0.2.0 |
| `snap_to` | fn | `pub fn snap_to(grid: f32) -> impl Fn(f32) -> f32` | 0.2.0 |
| `round_to` | fn | `pub fn round_to(decimals: u32) -> impl Fn(f32) -> f32` | 0.2.0 |

---

## Easing (`spanda::easing`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Easing` | enum | 30 named variants + parameterized | 0.1.0 |
| `apply` | fn | `pub fn apply(&self, t: f32) -> f32` | 0.1.0 |
| `name` | fn | `pub fn name(&self) -> &'static str` | 0.1.0 |
| `all_named` | fn | `pub fn all_named() -> &'static [Easing]` | 0.1.0 |

### Named variants (30)

`Linear`, `EaseInQuad`, `EaseOutQuad`, `EaseInOutQuad`, `EaseInCubic`, `EaseOutCubic`, `EaseInOutCubic`, `EaseInQuart`, `EaseOutQuart`, `EaseInOutQuart`, `EaseInQuint`, `EaseOutQuint`, `EaseInOutQuint`, `EaseInSine`, `EaseOutSine`, `EaseInOutSine`, `EaseInExpo`, `EaseOutExpo`, `EaseInOutExpo`, `EaseInCirc`, `EaseOutCirc`, `EaseInOutCirc`, `EaseInBack`, `EaseOutBack`, `EaseInOutBack`, `EaseInElastic`, `EaseOutElastic`, `EaseInOutElastic`, `EaseInBounce`, `EaseOutBounce`, `EaseInOutBounce`

### Parameterized variants

| Variant | Fields | Since |
|---------|--------|-------|
| `CubicBezier` | `(f32, f32, f32, f32)` | 0.5.0 |
| `Steps` | `(u32)` | 0.5.0 |
| `Custom` | `(fn(f32) -> f32)` | 0.1.0 |
| `RoughEase` | `{ strength: f32, points: u32, seed: u32 }` | 0.8.0 |
| `SlowMo` | `{ ratio: f32, power: f32, yoyo_mode: bool }` | 0.8.0 |
| `ExpoScale` | `{ start_scale: f32, end_scale: f32 }` | 0.8.0 |
| `Wiggle` | `{ frequency: f32, amplitude: f32 }` | 0.8.0 |
| `CustomBounce` | `{ strength: f32, squash: f32 }` | 0.8.0 |

---

## Spring (`spanda::spring`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Spring` | struct | `pub struct Spring` | 0.1.0 |
| `SpringN<T>` | struct | `pub struct SpringN<T: SpringAnimatable>` | 0.5.0 |
| `SpringConfig` | struct | `{ stiffness: f32, damping: f32, mass: f32, epsilon: f32 }` | 0.1.0 |
| `SpringAnimatable` | trait | `pub trait SpringAnimatable: Clone + 'static` | 0.5.0 |
| `Spring::new` | fn | `pub fn new(config: SpringConfig) -> Self` | 0.1.0 |
| `with_position` | fn | `pub fn with_position(self, pos: f32) -> Self` | 0.1.0 |
| `set_target` | fn | `pub fn set_target(&mut self, target: f32)` | 0.1.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.1.0 |
| `velocity` | fn | `pub fn velocity(&self) -> f32` | 0.1.0 |
| `is_settled` | fn | `pub fn is_settled(&self) -> bool` | 0.1.0 |
| `reset` | fn | `pub fn reset(&mut self)` | 0.1.0 |
| `gentle` | fn | `pub fn gentle() -> SpringConfig` | 0.1.0 |
| `wobbly` | fn | `pub fn wobbly() -> SpringConfig` | 0.1.0 |
| `stiff` | fn | `pub fn stiff() -> SpringConfig` | 0.1.0 |
| `slow` | fn | `pub fn slow() -> SpringConfig` | 0.1.0 |
| `SpringN::new` | fn | `pub fn new(config: SpringConfig, initial: T) -> Self` | 0.5.0 |
| `position` (SpringN) | fn | `pub fn position(&self) -> T` | 0.5.0 |
| `position_components` | fn | `pub fn position_components(&self) -> &[f32]` | 0.5.0 |
| `velocity_components` | fn | `pub fn velocity_components(&self) -> &[f32]` | 0.5.0 |
| `set_target` (SpringN) | fn | `pub fn set_target(&mut self, target: T)` | 0.5.0 |
| `is_settled` (SpringN) | fn | `pub fn is_settled(&self) -> bool` | 0.5.0 |

---

## KeyframeTrack (`spanda::keyframe`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `KeyframeTrack<T>` | struct | `pub struct KeyframeTrack<T: Animatable>` | 0.1.0 |
| `Keyframe<T>` | struct | `pub struct Keyframe<T> { time: f32, value: T, easing: Easing }` | 0.1.0 |
| `KeyframeTrack::new` | fn | `pub fn new(keyframes: Vec<(f32, T, Easing)>) -> Self` | 0.1.0 |
| `value` | fn | `pub fn value(&self) -> Option<T>` | 0.1.0 |
| `value_at` | fn | `pub fn value_at(&self, t: f32) -> Option<T>` | 0.9.2 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.1.0 |
| `duration` | fn | `pub fn duration(&self) -> f32` | 0.1.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.1.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.3.0 |

---

## Timeline & Sequence (`spanda::timeline`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Timeline` | struct | `pub struct Timeline` | 0.1.0 |
| `Sequence` | struct | `pub struct Sequence` | 0.3.0 |
| `Timeline::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, label: &str, animation: A, start: f32) -> &mut Self` | 0.1.0 |
| `add_pause` | fn | `pub fn add_pause(&mut self, time: f32)` | 0.9.2 |
| `call` | fn | `pub fn call<F: FnMut() + 'static>(&mut self, time: f32, callback: F)` | 0.9.2 |
| `get_entries_by_label` | fn | `pub fn get_entries_by_label<'a, F>(&'a self, predicate: F) -> impl Iterator<Item = &'a str>` | 0.9.2 |
| `total_duration` | fn | `pub fn total_duration(&self) -> f32` | 0.1.0 |
| `total_progress` | fn | `pub fn total_progress(&self) -> f32` | 0.9.2 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.1.0 |
| `seek` | fn | `pub fn seek(&mut self, t: f32)` | 0.3.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.3.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.3.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.2.0 |
| `stagger` | fn | `pub fn stagger(animations: Vec<Box<dyn Update>>, delay: f32) -> Timeline` | 0.2.0 |
| `Sequence::new` | fn | `pub fn new() -> Self` | 0.3.0 |
| `then` | fn | `pub fn then<A: Update + 'static>(self, animation: A) -> Self` | 0.3.0 |
| `then_delay` | fn | `pub fn then_delay(self, secs: f32) -> Self` | 0.3.0 |

---

## Motion Paths (`spanda::path`, `spanda::motion_path`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `MotionPath<T>` | struct | `pub struct MotionPath<T: Clone>` | 0.3.0 |
| `MotionPathTween<T>` | struct | `pub struct MotionPathTween<T: Interpolate + Clone>` | 0.3.0 |
| `BezierPath<T>` | enum | `Linear, Quadratic, Cubic` | 0.3.0 |
| `PathEvaluate<T>` | trait | `pub trait PathEvaluate<T> { fn evaluate(&self, t: f32) -> T; }` | 0.3.0 |
| `PolyPath` | struct | `pub struct PolyPath` | 0.5.0 |
| `CompoundPath` | struct | `pub struct CompoundPath` | 0.5.0 |
| `CatmullRomSpline` | struct | `pub struct CatmullRomSpline` | 0.5.0 |
| `PathCommand` | enum | `MoveTo, LineTo, QuadTo, CubicTo, Close` | 0.5.0 |
| `SvgPathParser` | struct | `pub struct SvgPathParser` | 0.5.0 |
| `SvgPathParser::parse` | fn | `pub fn parse(d: &str) -> Vec<PathCommand>` | 0.5.0 |
| `SvgPathParser::try_parse` | fn | `pub fn try_parse(d: &str) -> Result<Vec<PathCommand>, ParseError>` | 0.5.0 |
| `PolyPath::from_points` | fn | `pub fn from_points(points: Vec<[f32; 2]>) -> Self` | 0.5.0 |
| `from_points_with_tension` | fn | `pub fn from_points_with_tension(points: Vec<[f32; 2]>, tension: f32) -> Self` | 0.5.0 |
| `position` | fn | `pub fn position(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `tangent` | fn | `pub fn tangent(&self, u: f32) -> [f32; 2]` | 0.5.0 |
| `rotation` | fn | `pub fn rotation(&self, u: f32) -> f32` | 0.5.0 |
| `rotation_deg` | fn | `pub fn rotation_deg(&self, u: f32) -> f32` | 0.5.0 |
| `arc_length` | fn | `pub fn arc_length(&self) -> f32` | 0.5.0 |
| `start_offset` | fn | `pub fn start_offset(self, offset: f32) -> Self` | 0.5.0 |
| `end_offset` | fn | `pub fn end_offset(self, offset: f32) -> Self` | 0.5.0 |
| `get_relative_position` | fn | `pub fn get_relative_position(&self, point: [f32; 2]) -> f32` | 0.9.2 |
| `closest_point` | fn | `pub fn closest_point(&self, point: [f32; 2]) -> (f32, f32)` | 0.9.2 |
| `tangent_angle` | fn | `pub fn tangent_angle(tangent: [f32; 2]) -> f32` | 0.5.0 |
| `tangent_angle_deg` | fn | `pub fn tangent_angle_deg(tangent: [f32; 2]) -> f32` | 0.5.0 |

---

## MorphPath (`spanda::morph`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `MorphPath` | struct | `pub struct MorphPath` | 0.3.0 |
| `MorphPath::new` | fn | `pub fn new(from: Vec<PathCommand>, to: Vec<PathCommand>) -> Self` | 0.3.0 |
| `value` | fn | `pub fn value(&self) -> Vec<PathCommand>` | 0.3.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.3.0 |
| `is_complete` | fn | `pub fn is_complete(&self) -> bool` | 0.3.0 |
| `resample` | fn | `pub fn resample(commands: &[PathCommand], count: usize) -> Vec<PathCommand>` | 0.8.0 |
| `ShapeIndex` | enum | `ShapeIndex` | 0.9.2 |
| `ShapeIndex::auto` | fn | `pub fn auto(from: &[[f32; 2]], to: &[[f32; 2]]) -> Self` | 0.9.2 |
| `shape_index` | fn | `pub fn shape_index(mut self, index: ShapeIndex) -> Self` | 0.9.2 |

---

## SVG Draw (`spanda::svg_draw`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SvgDraw` | struct | `pub struct SvgDraw` | 0.3.0 |
| `SvgDraw::new` | fn | `pub fn new(total_length: f32) -> Self` | 0.3.0 |
| `dash_offset` | fn | `pub fn dash_offset(&self) -> f32` | 0.3.0 |
| `dash_array` | fn | `pub fn dash_array(&self) -> String` | 0.3.0 |
| `draw_on` | fn | `pub fn draw_on(path_length: f32) -> Tween<f32>` | 0.8.0 |
| `draw_on_reverse` | fn | `pub fn draw_on_reverse(path_length: f32) -> Tween<f32>` | 0.8.0 |

---

## Inertia (`spanda::inertia`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Inertia` | struct | `pub struct Inertia` | 0.3.0 |
| `InertiaN<T>` | struct | `pub struct InertiaN<T: SpringAnimatable>` | 0.5.0 |
| `InertiaConfig` | struct | `pub struct InertiaConfig { friction, velocity_threshold }` | 0.8.0 |
| `Inertia::new` | fn | `pub fn new(position: f32, velocity: f32) -> Self` | 0.3.0 |
| `with_config` | fn | `pub fn with_config(self, config: InertiaConfig) -> Self` | 0.8.0 |
| `kick` | fn | `pub fn kick(&mut self, velocity: f32)` | 0.8.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.3.0 |
| `velocity` | fn | `pub fn velocity(&self) -> f32` | 0.3.0 |
| `is_settled` | fn | `pub fn is_settled(&self) -> bool` | 0.3.0 |
| `default_flick` | fn | `pub fn default_flick() -> InertiaConfig` | 0.8.0 |
| `heavy` | fn | `pub fn heavy() -> InertiaConfig` | 0.8.0 |
| `snappy` | fn | `pub fn snappy() -> InertiaConfig` | 0.8.0 |

---

## Drag (`spanda::drag`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `DragState` | struct | `pub struct DragState` | 0.3.0 |
| `DragState::new` | fn | `pub fn new() -> Self` | 0.3.0 |
| `start` | fn | `pub fn start(&mut self, x: f32, y: f32, timestamp: f64)` | 0.3.0 |
| `update` | fn | `pub fn update(&mut self, x: f32, y: f32, timestamp: f64)` | 0.3.0 |
| `end` | fn | `pub fn end(&mut self, x: f32, y: f32, timestamp: f64)` | 0.3.0 |
| `delta` | fn | `pub fn delta(&self) -> [f32; 2]` | 0.3.0 |
| `velocity` | fn | `pub fn velocity(&self) -> [f32; 2]` | 0.3.0 |
| `is_dragging` | fn | `pub fn is_dragging(&self) -> bool` | 0.3.0 |
| `on_pointer_up` | fn | `pub fn on_pointer_up(&self) -> InertiaN<[f32; 2]>` | 0.8.0 |
| `on_drag_start` | fn | `pub fn on_drag_start<F: FnMut([f32; 2]) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_drag_end` | fn | `pub fn on_drag_end<F: FnMut([f32; 2], [f32; 2]) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_click` | fn | `pub fn on_click<F: FnMut([f32; 2]) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_throw_update` | fn | `pub fn on_throw_update<F: FnMut([f32; 2], [f32; 2]) + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `click_threshold` | field | `pub click_threshold: f32` | 0.9.2 |

---

## Clock (`spanda::clock`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `Clock` | trait | `pub trait Clock { fn delta(&self) -> f32; fn progress(&self) -> f32; }` | 0.1.0 |
| `ManualClock` | struct | `pub struct ManualClock` | 0.1.0 |
| `MockClock` | struct | `pub struct MockClock` | 0.1.0 |
| `StdClock` | struct | `pub struct StdClock` (std only) | 0.1.0 |
| `ManualClock::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `ManualClock::advance` | fn | `pub fn advance(&mut self, dt: f32)` | 0.1.0 |
| `MockClock::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `MockClock::set_delta` | fn | `pub fn set_delta(&mut self, dt: f32)` | 0.1.0 |

---

## Scroll (`spanda::scroll`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ScrollDriver` | struct | `pub struct ScrollDriver` | 0.3.0 |
| `ScrollClock` | struct | `pub struct ScrollClock` | 0.3.0 |
| `ScrollDriver::new` | fn | `pub fn new(start: f32, end: f32) -> Self` | 0.3.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.3.0 |
| `set_position` | fn | `pub fn set_position(&mut self, position: f32)` | 0.3.0 |
| `progress` | fn | `pub fn progress(&self) -> f32` | 0.3.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.3.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.3.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.3.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.3.0 |
| `clock` | fn | `pub fn clock(&self) -> &ScrollClock` | 0.3.0 |
| `nearest_snap_point` | fn | `pub fn nearest_snap_point(&self) -> Option<f32>` | 0.9.2 |
| `on_enter` | fn | `pub fn on_enter<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_leave` | fn | `pub fn on_leave<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_enter_back` | fn | `pub fn on_enter_back<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `on_leave_back` | fn | `pub fn on_leave_back<F: FnMut() + 'static>(&mut self, f: F) -> &mut Self` | 0.9.2 |
| `ScrollClock::new` | fn | `pub fn new(start: f32, end: f32) -> Self` | 0.3.0 |
| `set_range` | fn | `pub fn set_range(&mut self, start: f32, end: f32)` | 0.3.0 |

---

## Colour (`spanda::colour`) -- requires `palette` feature

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `InLab` | struct | `pub struct InLab(pub Srgba)` | 0.7.0 |
| `InOklch` | struct | `pub struct InOklch(pub Srgba)` | 0.7.0 |
| `InLinear` | struct | `pub struct InLinear(pub Srgba)` | 0.7.0 |
| `lerp_in_lab` | fn | `pub fn lerp_in_lab(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
| `lerp_in_oklch` | fn | `pub fn lerp_in_oklch(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
| `lerp_in_linear` | fn | `pub fn lerp_in_linear(a: Srgba, b: Srgba, t: f32) -> Srgba` | 0.7.0 |
| `parse_hex` | fn | `pub fn parse_hex(s: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |
| `parse_named` | fn | `pub fn parse_named(name: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |
| `parse_color` | fn | `pub fn parse_color(s: &str) -> Result<Srgba, ParseColorError>` | 0.9.2 |

### Palette `Interpolate` implementations

`Srgba`, `Srgb`, `LinSrgba`, `LinSrgb`, `Lab`, `Laba`, `Oklch`, `Oklcha`, `Hsla`

---

## Driver (`spanda::driver`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `AnimationDriver` | struct | `pub struct AnimationDriver` (std only) | 0.1.0 |
| `AnimationDriverArc` | struct | `pub struct AnimationDriverArc` (std only) | 0.1.0 |
| `AnimationId` | struct | `pub struct AnimationId(usize)` | 0.1.0 |
| `AnimationDriver::new` | fn | `pub fn new() -> Self` | 0.1.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.1.0 |
| `tick` | fn | `pub fn tick(&mut self, dt: f32)` | 0.1.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.3.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.3.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.1.0 |

---

## WASM (`spanda::integrations::wasm`) -- requires `wasm` feature

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `RafDriver` | struct | `pub struct RafDriver` | 0.5.0 |
| `RafDriver::new` | fn | `pub fn new() -> Self` | 0.5.0 |
| `add` | fn | `pub fn add<A: Update + 'static>(&mut self, animation: A) -> AnimationId` | 0.5.0 |
| `tick` | fn | `pub fn tick(&mut self, timestamp_ms: f64)` | 0.5.0 |
| `active_count` | fn | `pub fn active_count(&self) -> usize` | 0.5.0 |
| `cancel` | fn | `pub fn cancel(&mut self, id: AnimationId)` | 0.5.0 |
| `cancel_all` | fn | `pub fn cancel_all(&mut self)` | 0.5.0 |
| `pause` | fn | `pub fn pause(&mut self)` | 0.5.0 |
| `resume` | fn | `pub fn resume(&mut self)` | 0.5.0 |
| `is_paused` | fn | `pub fn is_paused(&self) -> bool` | 0.5.0 |
| `set_time_scale` | fn | `pub fn set_time_scale(&mut self, scale: f32)` | 0.5.0 |
| `on_visibility_change` | fn | `pub fn on_visibility_change(&mut self, hidden: bool)` | 0.5.0 |
| `start_raf_loop` | fn | `pub fn start_raf_loop(callback: impl FnMut(f64) + 'static)` | 0.5.0 |

---

## DOM Plugins (`spanda::integrations::wasm_dom`) -- requires `wasm-dom` feature

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `FlipAnimation` | struct | `pub struct FlipAnimation` | 0.5.0 |
| `FlipState` | struct | `pub struct FlipState` | 0.8.0 |
| `SplitText` | struct | `pub struct SplitText` | 0.6.0 |
| `SplitMode` | enum | `Chars, Words, Lines` | 0.6.0 |
| `ScrollSmoother` | struct | `pub struct ScrollSmoother` | 0.6.0 |
| `Draggable` | struct | `pub struct Draggable` | 0.6.0 |
| `Observer` | struct | `pub struct Observer` | 0.8.0 |
| `PointerEvent` | struct | `{ x, y, client_x, client_y, pressure, device, button, timestamp }` | 0.8.0 |
| `DeviceType` | enum | `Mouse, Touch, Pen` | 0.8.0 |
| `ObserverOptions` | struct | `{ prevent_default, capture, passive }` | 0.8.0 |
| `bind_with_options` | fn | `pub fn bind_with_options(element: &HtmlElement, options: ObserverOptions) -> Observer` | 0.9.2 |
| `SplitTextOptions` | struct | `{ word_delimiter, chars_class, words_class, lines_class }` | 0.9.2 |
| `from_str_with_options` | fn | `pub fn from_str_with_options(text: &str, options: SplitTextOptions) -> Self` | 0.9.2 |
| `rebuild` | fn | `pub fn rebuild(&self, options: SplitTextOptions) -> Self` | 0.9.2 |
| `FlipAnimation::on_enter` | fn | `pub fn on_enter<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |
| `FlipAnimation::on_leave` | fn | `pub fn on_leave<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |
| `FlipAnimation::on_complete` | fn | `pub fn on_complete<F: FnMut() + 'static>(mut self, f: F) -> Self` | 0.9.2 |

---

## GPU Compute (`spanda::gpu`) -- requires `gpu` feature

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `GpuAnimationBatch` | struct | `pub struct GpuAnimationBatch` | 0.9.0 |
| `GpuContext` | struct | `pub struct GpuContext` | 0.9.0 |
| `new_auto` | fn | `pub fn new_auto() -> Self` | 0.9.0 |
| `new_cpu_fallback` | fn | `pub fn new_cpu_fallback() -> Self` | 0.9.0 |
| `try_create_gpu_context` | fn | `pub async fn try_create_gpu_context() -> Option<GpuContext>` | 0.9.0 |
| `push` | fn | `pub fn push(&mut self, tween: Tween<f32>)` | 0.9.0 |
| `tick` | fn | `pub fn tick(&mut self, dt: f32)` | 0.9.0 |
| `read_back` | fn | `pub fn read_back(&self) -> &[f32]` | 0.9.0 |

---

## Layout Animation (`spanda::layout`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `LayoutAnimator` | struct | `pub struct LayoutAnimator` | 0.9.0 |
| `LayoutAnimation` | struct | `pub struct LayoutAnimation` | 0.9.0 |
| `Rect` | struct | `pub struct Rect { pub x, pub y, pub w, pub h }` | 0.9.0 |
| `SharedElementTransition` | struct | `pub struct SharedElementTransition` | 0.9.0 |
| `track` | fn | `pub fn track(&mut self, id: &str, rect: Rect)` | 0.9.0 |
| `compute_transitions` | fn | `pub fn compute_transitions(&mut self, new_rects: &[(&str, Rect)], dur: f32, ease: Easing)` | 0.9.0 |
| `update` | fn | `pub fn update(&mut self, dt: f32)` | 0.9.0 |
| `css_transform` | fn | `pub fn css_transform(&self, id: &str) -> Option<String>` | 0.9.0 |

---

## Gesture Recognition (`spanda::gesture`)

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `GestureRecognizer` | struct | `pub struct GestureRecognizer` | 0.9.0 |
| `GestureConfig` | struct | `pub struct GestureConfig` | 0.9.0 |
| `Gesture` | enum | `Tap, LongPress, Swipe, Pinch, Rotate` | 0.9.0 |
| `SwipeDirection` | enum | `Up, Down, Left, Right` | 0.9.0 |
| `new` | fn | `pub fn new() -> Self` | 0.9.0 |
| `with_config` | fn | `pub fn with_config(config: GestureConfig) -> Self` | 0.9.0 |
| `on_pointer_down` | fn | `pub fn on_pointer_down(&mut self, pointer: PointerData)` | 0.9.0 |
| `update` | fn | `pub fn update(&mut self, dt: f32) -> Option<Gesture>` | 0.9.0 |
| `on_pointer_up` | fn | `pub fn on_pointer_up(&mut self, pointer: PointerData) -> Option<Gesture>` | 0.9.0 |

---

## Bevy (`spanda::integrations::bevy`) -- requires `bevy` feature

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SpandaPlugin` | struct | `pub struct SpandaPlugin` | 0.5.0 |
| `TweenCompleted` | event | `pub struct TweenCompleted { pub entity: Entity }` | 0.5.0 |
| `SpringSettled` | event | `pub struct SpringSettled { pub entity: Entity }` | 0.5.0 |
| `tick_tweens<T>` | system | Ticks all `Tween<T>` components by frame dt | 0.5.0 |
| `tick_springs` | system | Ticks all `Spring` components by frame dt | 0.5.0 |
| `tick_spring_n<T>` | system | Ticks all `SpringN<T>` components by frame dt | 0.5.0 |
