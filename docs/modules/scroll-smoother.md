# ScrollSmoother

Smooth scrolling using spring physics. Intercepts native scroll and applies spring-based smoothing.

## Overview

`ScrollSmoother` wraps a content element and intercepts the browser's native scroll. Instead of jumping instantly to the scroll position, it applies a `Spring` for smooth, physics-based interpolation. The content element is translated via CSS `transform: translateY()`.

Requires `features = ["wasm-dom"]`.

---

## Quick Start

```rust
use spanda::integrations::scroll_smoother::ScrollSmoother;
use spanda::spring::SpringConfig;
use spanda::integrations::wasm::start_raf_loop;

let content = document.get_element_by_id("content").unwrap();
let html_element: web_sys::HtmlElement = content.unchecked_into();

let mut smoother = ScrollSmoother::new(html_element, SpringConfig::gentle());
smoother.attach();  // Start intercepting scroll

// Tick in rAF loop
start_raf_loop(move |_ts| {
    smoother.tick(1.0 / 60.0);
});

// To remove
// smoother.detach();
```

---

## Configuration

The spring controls smoothness:

| Preset | Feel |
|--------|------|
| `gentle()` | Very smooth, slight lag (best for content sites) |
| `stiff()` | Responsive, minimal lag |
| `wobbly()` | Bouncy feel (experimental) |

### Live tuning

```rust
smoother.spring_config_mut().stiffness = 80.0;
smoother.spring_config_mut().damping = 16.0;
```

---

## How it works

1. `attach()` sets `overflow: hidden` on the parent and listens for `scroll` events
2. On scroll, the target position updates but the element doesn't jump
3. `tick(dt)` advances the internal spring toward the target
4. The smoothed position is applied as `transform: translateY(-{pos}px)`
5. `detach()` removes listeners and restores original styles

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `ScrollSmoother` | struct | `pub struct ScrollSmoother` | 0.8.0 |
| `ScrollSmoother::new` | fn | `pub fn new(content_element: HtmlElement, config: SpringConfig) -> Self` | 0.8.0 |
| `attach` | fn | `pub fn attach(&mut self)` | 0.8.0 |
| `detach` | fn | `pub fn detach(&mut self)` | 0.8.0 |
| `tick` | fn | `pub fn tick(&mut self, dt: f32)` | 0.8.0 |
| `position` | fn | `pub fn position(&self) -> f32` | 0.8.0 |
| `target` | fn | `pub fn target(&self) -> f32` | 0.8.0 |
| `spring_config_mut` | fn | `pub fn spring_config_mut(&mut self) -> &mut SpringConfig` | 0.8.0 |
