# GPU Compute (spanda::gpu)

Hardware-accelerated rendering for massively parallel animation evaluation. Offloads large-scale animation workloads (thousands of homogeneous `f32` tweens) to the GPU using a `wgpu` compute shader.

## Overview

Complex particle systems or data visualisations often require tens of thousands of simultaneous tweens. Evaluating these on the CPU, even multithreaded, can become a bottleneck. The `GpuAnimationBatch` solves this by transferring animation data to GPU buffers and running a compiled WGSL compute shader to process them all simultaneously.

Available since **v0.9.2**. Requires the `gpu` feature.

---

## Quick Start

```rust
use spanda::gpu::GpuAnimationBatch;
use spanda::{Tween, Easing};

// Create a batch with automatic CPU fallback if no GPU adapter is found
let mut batch = GpuAnimationBatch::new_auto();

// Add 10,000 tweens (buffers resize automatically)
for i in 0..10_000 {
    batch.push(
        Tween::new(0.0_f32, 100.0)
            .duration(1.0)
            .easing(Easing::EaseInOutCubic)
            .build()
    );
}

// Tick the animation by delta time (e.g. 1/60th of a second)
batch.tick(1.0 / 60.0);

// Map the buffer and read back the interpolated positions
let positions: &[f32] = batch.read_back();
```

---

## Backend Fallbacks

Because `wgpu` requires a valid graphics adapter, initialisation can fail on headless CI servers or unsupported browsers. Spanda handles this gracefully:

* `GpuAnimationBatch::new_auto()`: Tries to acquire an adapter. If successful, uses the GPU backend. If it fails, it automatically instantiates the CPU fallback backend.
* `GpuAnimationBatch::new_cpu_fallback()`: Forces CPU evaluation explicitly. Useful for testing or debugging.

Regardless of the backend, the API (`push`, `tick`, `read_back`) remains exactly the same.

---

## Easing Limitations

Because the WGSL compute shader needs to implement easing functions natively without dynamic dispatch, only the most common core easing curves are currently mapped to the GPU:

* `Linear`
* `EaseInQuad`, `EaseOutQuad`, `EaseInOutQuad`
* `EaseInCubic`, `EaseOutCubic`, `EaseInOutCubic`
* `EaseInQuart`, `EaseOutQuart`, `EaseInOutQuart`

**Note:** If you push a tween using an unsupported easing (like `EaseInOutElastic`), the GPU shader will automatically fall back to `Linear` for that tween.

---

## Context Sharing

If you are running multiple discrete batches, you should share the `wgpu::Device` and `wgpu::Queue` to avoid heavy reallocation overhead:

```rust
use spanda::gpu::{GpuAnimationBatch, try_create_gpu_context};
use std::sync::Arc;

async fn init_animation() {
    if let Some(ctx) = try_create_gpu_context().await {
        let shared_ctx = Arc::new(ctx);
        
        let batch_a = GpuAnimationBatch::new_gpu(shared_ctx.clone());
        let batch_b = GpuAnimationBatch::new_gpu(shared_ctx.clone());
    }
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `GpuAnimationBatch` | struct | `pub struct GpuAnimationBatch` | 0.9.0 |
| `GpuContext` | struct | `pub struct GpuContext { pub device: Device, pub queue: Queue }` | 0.9.0 |
| `new_auto` | fn | `pub fn new_auto() -> Self` | 0.9.0 |
| `new_gpu` | fn | `pub fn new_gpu(ctx: Arc<GpuContext>) -> Self` | 0.9.0 |
| `new_cpu_fallback` | fn | `pub fn new_cpu_fallback() -> Self` | 0.9.0 |
| `try_create_gpu_context` | fn | `pub fn try_create_gpu_context() -> Option<GpuContext>` | 0.9.0 |
| `push` | fn | `pub fn push(&mut self, tween: Tween<f32>) -> usize` | 0.9.0 |
| `tick` | fn | `pub fn tick(&mut self, dt: f32)` | 0.9.0 |
| `read_back` | fn | `pub fn read_back(&self) -> &[f32]` | 0.9.0 |
| `len` | fn | `pub fn len(&self) -> usize` | 0.9.0 |
| `is_gpu` | fn | `pub fn is_gpu(&self) -> bool` | 0.9.0 |
