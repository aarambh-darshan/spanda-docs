# Dioxus Integration

Coroutine-based animation patterns for Dioxus applications. Drive spanda animations from Dioxus hooks and async tasks.

## Overview

Dioxus uses a virtual DOM model with hooks for state management. spanda integrates through Dioxus's `use_coroutine` and `use_future` hooks, which provide async tasks that can run animation loops and update state. The pattern is straightforward: spawn a coroutine that ticks animations and writes results to state hooks.

No special feature flag is required beyond `wasm` for browser targets or the default `std` for desktop.

```toml
[dependencies]
spanda = { version = "0.9.2", features = ["wasm"] }  # for web
# or just spanda = "0.9.2" for desktop
dioxus = "0.5"
```

---

## Pattern 1: Animated Value Hook

Create a reusable hook that drives a tween:

```rust
use dioxus::prelude::*;
use spanda::{Tween, Easing};
use spanda::traits::Update;

#[component]
fn FadeInText() -> Element {
    let mut opacity = use_signal(|| 0.0_f32);

    use_future(move || async move {
        let mut tween = Tween::new(0.0_f32, 1.0)
            .duration(0.5)
            .easing(Easing::EaseOutCubic)
            .build();

        loop {
            gloo_timers::future::TimeoutFuture::new(16).await; // ~60fps
            tween.update(1.0 / 60.0);
            opacity.set(tween.value());

            if tween.is_complete() { break; }
        }
    });

    rsx! {
        div {
            style: "opacity: {opacity:.3}",
            "Hello from Dioxus!"
        }
    }
}
```

---

## Pattern 2: Spring with Coroutine

Use `use_coroutine` for interactive spring animations that respond to messages:

```rust
use dioxus::prelude::*;
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

enum SpringMsg {
    SetTarget(f32),
}

#[component]
fn SpringSlider() -> Element {
    let mut position = use_signal(|| 0.0_f32);

    let coroutine = use_coroutine(move |mut rx: UnboundedReceiver<SpringMsg>| async move {
        let mut spring = Spring::new(SpringConfig::wobbly());

        loop {
            // Check for new target
            while let Ok(Some(msg)) = rx.try_next() {
                match msg {
                    SpringMsg::SetTarget(target) => spring.set_target(target),
                }
            }

            spring.update(1.0 / 60.0);
            position.set(spring.position());

            gloo_timers::future::TimeoutFuture::new(16).await;
        }
    });

    rsx! {
        div {
            style: "transform: translateX({position}px)",
            "Drag me"
        }
        button {
            onclick: move |_| coroutine.send(SpringMsg::SetTarget(200.0)),
            "Move Right"
        }
        button {
            onclick: move |_| coroutine.send(SpringMsg::SetTarget(0.0)),
            "Move Left"
        }
    }
}
```

---

## Pattern 3: Multi-Property Timeline

Animate several CSS properties with a coordinated timeline:

```rust
use dioxus::prelude::*;
use spanda::{Tween, Easing};
use spanda::traits::Update;

#[component]
fn CardEntrance() -> Element {
    let mut opacity = use_signal(|| 0.0_f32);
    let mut y_offset = use_signal(|| 30.0_f32);
    let mut scale = use_signal(|| 0.9_f32);

    use_future(move || async move {
        let mut fade = Tween::new(0.0_f32, 1.0)
            .duration(0.4)
            .easing(Easing::EaseOutCubic)
            .build();
        let mut slide = Tween::new(30.0_f32, 0.0)
            .duration(0.5)
            .easing(Easing::EaseOutCubic)
            .build();
        let mut grow = Tween::new(0.9_f32, 1.0)
            .duration(0.35)
            .easing(Easing::EaseOutBack)
            .build();

        loop {
            gloo_timers::future::TimeoutFuture::new(16).await;
            let dt = 1.0 / 60.0;

            fade.update(dt);
            slide.update(dt);
            grow.update(dt);

            opacity.set(fade.value());
            y_offset.set(slide.value());
            scale.set(grow.value());

            if fade.is_complete() && slide.is_complete() && grow.is_complete() {
                break;
            }
        }
    });

    rsx! {
        div {
            style: "opacity: {opacity:.3}; transform: translateY({y_offset}px) scale({scale})",
            "Animated card"
        }
    }
}
```

---

## Pattern 4: Desktop App Animation

For Dioxus desktop, use `std::time::Instant` for accurate timing:

```rust
use dioxus::prelude::*;
use spanda::{Tween, Easing};
use spanda::traits::Update;
use std::time::Instant;

#[component]
fn DesktopAnimation() -> Element {
    let mut value = use_signal(|| 0.0_f32);

    use_future(move || async move {
        let mut tween = Tween::new(0.0_f32, 100.0)
            .duration(1.0)
            .easing(Easing::EaseOutElastic)
            .build();

        let mut last = Instant::now();

        loop {
            tokio::time::sleep(std::time::Duration::from_millis(16)).await;
            let now = Instant::now();
            let dt = now.duration_since(last).as_secs_f32();
            last = now;

            tween.update(dt);
            value.set(tween.value());

            if tween.is_complete() { break; }
        }
    });

    rsx! {
        div {
            style: "width: {value}px; height: 20px; background: blue;",
        }
    }
}
```

---

## Pattern 5: Route Transition

Animate between pages on route changes:

```rust
use dioxus::prelude::*;
use spanda::{Tween, Easing};
use spanda::traits::Update;

#[component]
fn AnimatedOutlet() -> Element {
    let mut opacity = use_signal(|| 0.0_f32);
    let route = use_route::<Route>();

    // Re-run entrance animation on route change
    use_effect(move || {
        let _route = route; // Track route changes
        opacity.set(0.0);

        spawn(async move {
            let mut tween = Tween::new(0.0_f32, 1.0)
                .duration(0.3)
                .easing(Easing::EaseOutCubic)
                .build();

            loop {
                gloo_timers::future::TimeoutFuture::new(16).await;
                tween.update(1.0 / 60.0);
                opacity.set(tween.value());
                if tween.is_complete() { break; }
            }
        });
    });

    rsx! {
        div {
            style: "opacity: {opacity:.3}",
            Outlet::<Route> {}
        }
    }
}
```

---

## Tips

- Use `use_future` for one-shot animations and `use_coroutine` for interactive animations that receive messages.
- For web targets, use `gloo_timers` for async delays. For desktop, use `tokio::time::sleep`.
- Keep animation state in signals -- Dioxus will efficiently re-render only the affected elements.
- Springs work best for interactive UI (drag, hover, scroll) since they handle interruptions naturally.
- For complex coordinated animations, consider using spanda's `Timeline` to manage sequencing.
