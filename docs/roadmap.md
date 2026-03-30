# Roadmap

Future plans for spanda. This roadmap outlines what has been delivered, what is actively being developed, and the vision for 1.0 stability.

---

## Current Status: v0.9.0

spanda v0.9.0 is the most feature-complete release to date, introducing hardware-accelerated rendering and advanced layout features:

| Area | Status |
|------|--------|
| Core traits, Tween, Keyframe, Timeline, Sequence | Stable |
| 38+ easing curves (including 5 advanced parameterized) | Stable |
| Spring + SpringN\\<T\\> physics | Stable |
| Clock, Driver, AnimationDriver | Stable |
| Motion paths (PolyPath, CompoundPath, SvgPathParser) | Stable |
| ScrollDriver / ScrollClock | Stable |
| DrawSVG, MorphPath | Stable |
| Inertia, DragState | Stable |
| Colour interpolation (Lab, Oklch, Linear) | Stable |
| WASM-DOM plugins (Observer, FLIP, SplitText, etc.) | Stable |
| Bevy integration | Stable |
| WASM / RafDriver | Stable |
| GPU batch compute shaders (wgpu) | New in 0.9 |
| Layout Animation (FLIP) | New in 0.9 |
| Gesture Recognition (Tap, Swipe, Pinch, Rotate) | New in 0.9 |

---

## v1.0.0 -- Stable Release (Planned)

The 1.0 release marks API stability. No breaking changes will be introduced until 2.0.

### Stable API

- All public types, traits, and functions frozen
- Semantic versioning guarantee: patch and minor releases are backwards-compatible
- Deprecation warnings for at least one minor version before removal

### Full Documentation

- Complete `docs.rs` coverage for every public item
- Comprehensive guide with tutorials for each module
- Cookbook with 20+ real-world recipes
- Migration guide from GSAP/Framer Motion/CSS Animations

### Benchmarks

```
Easing::apply (31 curves)     ... 2-5 ns per call
Tween::update (f32)           ... 8-12 ns per tick
SpringN<[f32;4]>::update      ... 15-20 ns per tick
Timeline (10 entries)         ... 80-120 ns per tick
MorphPath (100 points)        ... 200-400 ns per tick
```

Planned benchmark infrastructure:
- `criterion` benchmarks for all core types
- Comparison tables against CSS transitions and Web Animations API
- Memory allocation tracking (zero-alloc paths documented)
- WASM-specific benchmarks (wasm-bindgen overhead)

### Community Plugins

An ecosystem of community-contributed extensions:

- `spanda-particles` -- particle system integration
- `spanda-lottie` -- Lottie/Bodymovin JSON animation import
- `spanda-svg` -- full SVG animation pipeline (not just draw/morph)
- `spanda-audio` -- audio-reactive animation (FFT-driven parameters)
- `spanda-bevy-ui` -- Bevy UI component animation shortcuts

Plugin API:

```rust
use spanda::plugin::{AnimationPlugin, PluginContext};

pub struct MyPlugin;

impl AnimationPlugin for MyPlugin {
    fn name(&self) -> &str { "my-plugin" }
    fn init(&mut self, ctx: &mut PluginContext) {
        ctx.register_easing("my-ease", |t| t * t * (3.0 - 2.0 * t));
        ctx.register_modifier("my-snap", |v: f32| (v * 4.0).round() / 4.0);
    }
}
```

### CI and Quality

- GitHub Actions CI for `stable`, `nightly`, `no_std`, WASM, and Bevy targets
- Property-based tests (proptest) for numerical correctness
- Miri testing for undefined behaviour detection
- Minimum supported Rust version (MSRV) policy: current stable minus two

---

## Beyond 1.0

Ideas under consideration for future major versions:

- **Declarative animation DSL** -- proc macro for compile-time animation definitions
- **Animation graph** -- node-based composition with blend trees (similar to Bevy's animation graph)
- **Network sync** -- deterministic animation playback across networked clients
- **Native platform integrations** -- CoreAnimation (macOS/iOS), Animator (Android)
- **Timeline editor** -- visual timeline editing tool with live preview

---

## Contributing

spanda welcomes contributions. Areas where help is especially appreciated:

- Additional easing curves and spring presets
- Framework integration examples (Yew, Sycamore, Iced)
- Performance optimization and benchmarking
- Documentation improvements and tutorials
- Bug reports and feature requests

See the repository README for contribution guidelines.
