# Leptos Integration

Reactive animation patterns for Leptos applications. Drive spanda tweens and springs from Leptos signals and effects.

## Overview

spanda integrates naturally with Leptos's reactive system. Tweens and springs produce values; Leptos signals propagate those values to the view layer. The key pattern is to run an animation loop inside a `create_effect` or a spawned task, writing animation values into signals that drive the UI.

No special feature flag is required -- the standard `wasm` feature provides everything needed.

```toml
[dependencies]
spanda = { version = "0.9.2", features = ["wasm"] }
leptos = "0.6"
```

---

## Pattern 1: Signal-Driven Tween

Use a Leptos signal to hold the current animation value, updated each frame:

```rust
use leptos::*;
use spanda::{Tween, Easing};
use spanda::traits::Update;
use spanda::integrations::wasm::start_raf_loop;

#[component]
pub fn FadeIn() -> impl IntoView {
    let (opacity, set_opacity) = create_signal(0.0_f32);

    create_effect(move |_| {
        let mut tween = Tween::new(0.0_f32, 1.0)
            .duration(0.5)
            .easing(Easing::EaseOutCubic)
            .build();

        start_raf_loop(move |ts| {
            let dt = compute_dt(ts);
            tween.update(dt);
            set_opacity.set(tween.value());
        });
    });

    view! {
        <div style:opacity=move || format!("{:.3}", opacity.get())>
            "Hello, animated world!"
        </div>
    }
}
```

---

## Pattern 2: Spring-Driven Position

Springs respond to target changes reactively. When a signal changes, update the spring target:

```rust
use leptos::*;
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

#[component]
pub fn SpringButton() -> impl IntoView {
    let (x, set_x) = create_signal(0.0_f32);
    let (target, set_target) = create_signal(0.0_f32);

    create_effect(move |_| {
        let mut spring = Spring::new(SpringConfig::wobbly());

        start_raf_loop(move |_ts| {
            spring.set_target(target.get_untracked());
            spring.update(1.0 / 60.0);
            set_x.set(spring.position());
        });
    });

    view! {
        <button
            style:transform=move || format!("translateX({}px)", x.get())
            on:click=move |_| set_target.update(|t| *t += 50.0)
        >
            "Click to move"
        </button>
    }
}
```

---

## Pattern 3: Timeline with Multiple Signals

Animate several properties simultaneously using a `Timeline`:

```rust
use leptos::*;
use spanda::{Timeline, Tween, Easing};
use spanda::traits::Update;

#[component]
pub fn CardEntrance() -> impl IntoView {
    let (opacity, set_opacity) = create_signal(0.0_f32);
    let (y_offset, set_y_offset) = create_signal(20.0_f32);
    let (scale, set_scale) = create_signal(0.95_f32);

    create_effect(move |_| {
        let mut fade = Tween::new(0.0_f32, 1.0).duration(0.4).build();
        let mut slide = Tween::new(20.0_f32, 0.0).duration(0.5)
            .easing(Easing::EaseOutCubic).build();
        let mut grow = Tween::new(0.95_f32, 1.0).duration(0.3)
            .easing(Easing::EaseOutBack).build();

        start_raf_loop(move |_ts| {
            let dt = 1.0 / 60.0;
            fade.update(dt);
            slide.update(dt);
            grow.update(dt);

            set_opacity.set(fade.value());
            set_y_offset.set(slide.value());
            set_scale.set(grow.value());
        });
    });

    view! {
        <div
            style:opacity=move || format!("{:.3}", opacity.get())
            style:transform=move || format!(
                "translateY({}px) scale({})",
                y_offset.get(),
                scale.get()
            )
        >
            <p>"Animated card content"</p>
        </div>
    }
}
```

---

## Pattern 4: Scroll-Linked Animation

Use `ScrollDriver` with Leptos scroll events:

```rust
use leptos::*;
use spanda::scroll::ScrollDriver;
use spanda::{Tween, Easing};

#[component]
pub fn ScrollReveal() -> impl IntoView {
    let (progress, set_progress) = create_signal(0.0_f32);

    let on_scroll = move |_| {
        let scroll_y = window().scroll_y().unwrap_or(0.0) as f32;
        // Map scroll 200-800px to animation 0-100%
        let p = ((scroll_y - 200.0) / 600.0).clamp(0.0, 1.0);
        set_progress.set(p);
    };

    view! {
        <div on:scroll=on_scroll style:opacity=move || format!("{:.3}", progress.get())>
            "Revealed on scroll"
        </div>
    }
}
```

---

## Pattern 5: Hover Spring

Animate on mouse enter/leave with spring physics:

```rust
use leptos::*;
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;

#[component]
pub fn HoverCard() -> impl IntoView {
    let (scale, set_scale) = create_signal(1.0_f32);
    let (hovered, set_hovered) = create_signal(false);

    create_effect(move |_| {
        let mut spring = Spring::new(SpringConfig::stiff());

        start_raf_loop(move |_| {
            let target = if hovered.get_untracked() { 1.05 } else { 1.0 };
            spring.set_target(target);
            spring.update(1.0 / 60.0);
            set_scale.set(spring.position());
        });
    });

    view! {
        <div
            style:transform=move || format!("scale({})", scale.get())
            on:mouseenter=move |_| set_hovered.set(true)
            on:mouseleave=move |_| set_hovered.set(false)
        >
            "Hover me"
        </div>
    }
}
```

---

## Tips

- Use `get_untracked()` inside the rAF loop to read signals without creating reactive dependencies.
- Prefer springs over tweens for interactive animations (hover, drag, scroll) since they handle target changes gracefully.
- For one-shot animations (page entrance, route transitions), tweens with timelines are simpler.
- Keep the rAF loop light -- only update signals, let Leptos handle DOM diffing.
