# Bevy Integration

`SpandaPlugin` for the Bevy game engine. Automatically ticks tweens and springs as ECS components, with Bevy events for animation completion.

## Overview

The Bevy integration adds spanda animation primitives as native Bevy components. `SpandaPlugin` registers systems that automatically call `update(dt)` on every `Tween` and `Spring` component each frame. Completed animations emit Bevy events that you can react to in your game logic.

Requires `features = ["bevy"]`.

```toml
[dependencies]
spanda = { version = "0.9.2", features = ["bevy"] }
bevy = "0.18.1"
```

---

## Quick Start

```rust
use bevy::prelude::*;
use spanda::integrations::bevy::SpandaPlugin;
use spanda::{Tween, Easing};

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_plugins(SpandaPlugin)
        .add_systems(Startup, setup)
        .add_systems(Update, read_animation_values)
        .run();
}

fn setup(mut commands: Commands) {
    commands.spawn((
        SpriteBundle { /* ... */ },
        Tween::new(0.0_f32, 100.0)
            .duration(2.0)
            .easing(Easing::EaseOutElastic)
            .build(),
    ));
}

fn read_animation_values(query: Query<(&Transform, &Tween<f32>)>) {
    for (transform, tween) in &query {
        let animated_value = tween.value();
        // Apply to transform, sprite, material, etc.
    }
}
```

---

## SpandaPlugin

The plugin registers the following systems in the `Update` schedule:

```rust
use spanda::integrations::bevy::SpandaPlugin;

App::new()
    .add_plugins(SpandaPlugin)
    // Registers:
    // - tick_tweens<f32> (and other common types)
    // - tick_springs
    // - tick_spring_n
    // - emit_tween_completed events
    // - emit_spring_settled events
```

### What the plugin does

1. Reads `Time<Virtual>` to get the frame delta
2. Calls `update(dt)` on every `Tween<T>` component
3. Calls `update(dt)` on every `Spring` and `SpringN<T>` component
4. Sends `TweenCompleted` events for tweens that just finished
5. Sends `SpringSettled` events for springs that just settled

---

## Tween Components

`Tween<T>` implements `Component` when the `bevy` feature is enabled:

```rust
use bevy::prelude::*;
use spanda::{Tween, Easing, Loop};

fn spawn_animated_entity(mut commands: Commands) {
    commands.spawn((
        SpriteBundle::default(),
        Tween::new(0.0_f32, 360.0)
            .duration(3.0)
            .easing(Easing::EaseInOutSine)
            .looping(Loop::Forever)
            .build(),
    ));
}

fn apply_rotation(mut query: Query<(&mut Transform, &Tween<f32>)>) {
    for (mut transform, tween) in &mut query {
        transform.rotation = Quat::from_rotation_z(tween.value().to_radians());
    }
}
```

### Multi-dimensional tweens

```rust
// Animate position as [f32; 3]
commands.spawn((
    TransformBundle::default(),
    Tween::new([0.0_f32, 0.0, 0.0], [100.0, 50.0, 0.0])
        .duration(1.5)
        .easing(Easing::EaseOutCubic)
        .build(),
));

fn apply_position(mut query: Query<(&mut Transform, &Tween<[f32; 3]>)>) {
    for (mut transform, tween) in &mut query {
        let [x, y, z] = tween.value();
        transform.translation = Vec3::new(x, y, z);
    }
}
```

---

## Spring Components

```rust
use spanda::spring::{Spring, SpringN, SpringConfig};

fn spawn_spring_entity(mut commands: Commands) {
    let mut spring = Spring::new(SpringConfig::wobbly());
    spring.set_target(200.0);

    commands.spawn((
        SpriteBundle::default(),
        spring,
    ));
}

fn apply_spring_position(mut query: Query<(&mut Transform, &Spring)>) {
    for (mut transform, spring) in &mut query {
        transform.translation.x = spring.position();
    }
}
```

### Multi-dimensional springs

```rust
fn spawn_2d_spring(mut commands: Commands) {
    let mut spring = SpringN::new(SpringConfig::gentle(), [0.0_f32, 0.0]);
    spring.set_target([200.0, 100.0]);

    commands.spawn((
        SpriteBundle::default(),
        spring,
    ));
}

fn apply_2d_spring(mut query: Query<(&mut Transform, &SpringN<[f32; 2]>)>) {
    for (mut transform, spring) in &mut query {
        let [x, y] = spring.position();
        transform.translation = Vec3::new(x, y, 0.0);
    }
}
```

---

## Events

### TweenCompleted

Fired when a tween reaches its end:

```rust
use spanda::integrations::bevy::TweenCompleted;

fn on_tween_done(
    mut events: MessageReader<TweenCompleted>,
    mut commands: Commands,
) {
    for event in events.read() {
        // event.entity -- the entity whose tween completed
        // Despawn, start a new animation, trigger game logic, etc.
        commands.entity(event.entity).despawn();
    }
}
```

### SpringSettled

Fired when a spring's velocity drops below epsilon:

```rust
use spanda::integrations::bevy::SpringSettled;

fn on_spring_settled(mut events: MessageReader<SpringSettled>) {
    for event in events.read() {
        info!("Spring on entity {:?} has settled", event.entity);
    }
}
```

---

## Updating Targets at Runtime

Change tween or spring targets in response to game events:

```rust
fn retarget_spring_on_click(
    mouse: Res<ButtonInput<MouseButton>>,
    windows: Query<&Window>,
    mut springs: Query<&mut SpringN<[f32; 2]>>,
) {
    if mouse.just_pressed(MouseButton::Left) {
        if let Some(cursor_pos) = windows.single().cursor_position() {
            for mut spring in &mut springs {
                spring.set_target([cursor_pos.x, cursor_pos.y]);
            }
        }
    }
}
```

---

## Removing Completed Animations

Tweens that complete with `Loop::Once` stop updating but remain as components. To clean up:

```rust
fn cleanup_completed_tweens(
    mut commands: Commands,
    query: Query<(Entity, &Tween<f32>), Changed<Tween<f32>>>,
) {
    for (entity, tween) in &query {
        if tween.is_complete() {
            commands.entity(entity).remove::<Tween<f32>>();
        }
    }
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SpandaPlugin` | struct | `pub struct SpandaPlugin` | 0.5.0 |
| `TweenCompleted` | event | `pub struct TweenCompleted { pub entity: Entity }` | 0.5.0 |
| `SpringSettled` | event | `pub struct SpringSettled { pub entity: Entity }` | 0.5.0 |
| `tick_tweens<T>` | system | Ticks all `Tween<T>` components | 0.5.0 |
| `tick_springs` | system | Ticks all `Spring` components | 0.5.0 |
| `tick_spring_n<T>` | system | Ticks all `SpringN<T>` components | 0.5.0 |
