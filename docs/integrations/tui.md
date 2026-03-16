# TUI / Ratatui Integration

Animate terminal user interfaces with spanda. Drive tweens and springs from your event loop using `ManualClock` for frame-accurate timing.

## Overview

Terminal UI frameworks like ratatui render at a fixed frame rate (typically 30-60 fps). spanda animations integrate by computing `dt` from your event loop tick rate and calling `update(dt)` each frame. This works with the default `std` feature -- no WASM or special flags needed.

```toml
[dependencies]
spanda = "0.8"
ratatui = "0.26"
crossterm = "0.27"
```

---

## Basic Setup

### Animation state struct

Keep all animated values in your app state:

```rust
use spanda::{Tween, Easing};
use spanda::spring::{Spring, SpringConfig};
use spanda::traits::Update;
use std::time::Instant;

struct App {
    scroll_spring: Spring,
    fade_tween: Tween<f32>,
    progress_tween: Tween<f32>,
    last_tick: Instant,
}

impl App {
    fn new() -> Self {
        let mut scroll = Spring::new(SpringConfig::gentle());
        scroll.set_target(0.0);

        Self {
            scroll_spring: scroll,
            fade_tween: Tween::new(0.0_f32, 1.0)
                .duration(0.3)
                .easing(Easing::EaseOutCubic)
                .build(),
            progress_tween: Tween::new(0.0_f32, 100.0)
                .duration(2.0)
                .easing(Easing::EaseInOutCubic)
                .build(),
            last_tick: Instant::now(),
        }
    }

    fn tick(&mut self) {
        let now = Instant::now();
        let dt = now.duration_since(self.last_tick).as_secs_f32();
        self.last_tick = now;

        self.scroll_spring.update(dt);
        self.fade_tween.update(dt);
        self.progress_tween.update(dt);
    }
}
```

---

## Event Loop Integration

### With crossterm

```rust
use crossterm::event::{self, Event, KeyCode};
use std::time::Duration;

fn run_app(terminal: &mut Terminal<impl Backend>, mut app: App) -> Result<()> {
    let tick_rate = Duration::from_millis(16); // ~60fps

    loop {
        terminal.draw(|f| ui(f, &app))?;

        if event::poll(tick_rate)? {
            if let Event::Key(key) = event::read()? {
                match key.code {
                    KeyCode::Char('q') => return Ok(()),
                    KeyCode::Down => {
                        let target = app.scroll_spring.position() + 3.0;
                        app.scroll_spring.set_target(target);
                    }
                    KeyCode::Up => {
                        let target = (app.scroll_spring.position() - 3.0).max(0.0);
                        app.scroll_spring.set_target(target);
                    }
                    _ => {}
                }
            }
        }

        app.tick(); // Advance all animations
    }
}
```

---

## Rendering Animated Values

### Smooth scrolling

Use a spring to smooth scroll offset:

```rust
use ratatui::prelude::*;
use ratatui::widgets::*;

fn ui(f: &mut Frame, app: &App) {
    let items: Vec<ListItem> = (0..100)
        .map(|i| ListItem::new(format!("Item {i}")))
        .collect();

    let scroll_offset = app.scroll_spring.position().max(0.0) as u16;

    let list = List::new(items)
        .block(Block::default().borders(Borders::ALL).title("Smooth Scroll"));

    // Use scroll offset to render the visible window
    f.render_stateful_widget(
        list,
        f.size(),
        &mut ListState::default().with_offset(scroll_offset as usize),
    );
}
```

### Progress bar animation

```rust
fn render_progress(f: &mut Frame, area: Rect, app: &App) {
    let progress = app.progress_tween.value();
    let gauge = Gauge::default()
        .block(Block::default().borders(Borders::ALL).title("Loading"))
        .gauge_style(Style::default().fg(Color::Cyan))
        .percent(progress as u16);

    f.render_widget(gauge, area);
}
```

### Fade-in text

Map opacity (0.0--1.0) to terminal colours:

```rust
fn render_fade_text(f: &mut Frame, area: Rect, app: &App) {
    let opacity = app.fade_tween.value();

    // Map 0.0-1.0 to grayscale (232-255 in 256-colour terminals)
    let grey = (232.0 + opacity * 23.0) as u8;
    let style = Style::default().fg(Color::Indexed(grey));

    let text = Paragraph::new("This text fades in")
        .style(style);

    f.render_widget(text, area);
}
```

---

## Animated Tab Indicator

Spring-animated tab selection indicator:

```rust
struct TabApp {
    selected: usize,
    indicator_spring: Spring,
}

impl TabApp {
    fn select_tab(&mut self, index: usize) {
        self.selected = index;
        self.indicator_spring.set_target(index as f32 * 15.0); // 15 chars per tab
    }

    fn render_tabs(&self, f: &mut Frame, area: Rect) {
        let titles = vec!["Home", "Settings", "About"];
        let tabs = Tabs::new(titles)
            .block(Block::default().borders(Borders::ALL))
            .select(self.selected);

        f.render_widget(tabs, area);

        // Render animated underline at spring position
        let x = area.x + self.indicator_spring.position() as u16;
        let underline_area = Rect::new(x, area.y + area.height - 1, 10, 1);
        let indicator = Block::default()
            .style(Style::default().bg(Color::Cyan));
        f.render_widget(indicator, underline_area);
    }
}
```

---

## Notification Toast

Tween-animated notification that slides in and fades out:

```rust
struct Toast {
    message: String,
    slide_tween: Tween<f32>,
    fade_tween: Tween<f32>,
}

impl Toast {
    fn new(message: &str) -> Self {
        Self {
            message: message.to_string(),
            slide_tween: Tween::new(20.0_f32, 0.0)
                .duration(0.3)
                .easing(Easing::EaseOutCubic)
                .build(),
            fade_tween: Tween::new(1.0_f32, 0.0)
                .duration(0.5)
                .delay(2.0) // Start fading after 2 seconds
                .easing(Easing::EaseInCubic)
                .build(),
        }
    }

    fn tick(&mut self, dt: f32) {
        self.slide_tween.update(dt);
        self.fade_tween.update(dt);
    }

    fn is_done(&self) -> bool {
        self.fade_tween.is_complete()
    }
}
```

---

## Tips

- Use `Spring` for interactive values (scroll position, cursor following) since they handle target changes gracefully mid-animation.
- Use `Tween` for one-shot transitions (fade in, progress bar) with a known start and end.
- Set your event loop tick rate to at least 30fps (33ms) for smooth animation. 60fps (16ms) is ideal.
- Map float animation values to terminal attributes: colours (indexed 0-255), positions (integer rows/columns), widths (integer cells).
- For `no_std` TUI applications (e.g., embedded serial console), all core types work without `std`. Use `ManualClock` to supply delta time manually.
