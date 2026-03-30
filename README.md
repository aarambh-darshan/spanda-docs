# Spanda Documentation

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/aarambh-darshan)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?logo=buymeacoffee)](https://buymeacoffee.com/aarambhdevhub)

Official documentation for **Spanda**, a high-performance animation engine written in Rust.

This repository contains the full documentation for the **Spanda** library in Markdown format, including guides, module references, integrations, and API explanations.

The documentation is designed to be easy to read directly on GitHub and simple to maintain.

---

# About Spanda

Spanda is a general-purpose animation engine built entirely in Rust.

It provides powerful animation tools for multiple environments:

* Web (WebAssembly)
* Native Rust applications
* Terminal / TUI interfaces
* Game engines
* Modern Rust UI frameworks

Spanda focuses on **performance, portability, and flexibility**, enabling developers to build complex animations across platforms using a single Rust library.

---

# Documentation Contents

This repository contains the following documentation sections.

## Getting Started

Guides for new users:

* docs/getting-started.md
* docs/installation.md
* docs/quick-start.md
* docs/feature-flags.md
* docs/no-std.md

---

# Core Modules

Core animation components of Spanda.

* traits
* easing
* tween
* keyframe
* timeline
* spring
* clock
* modifiers

Documentation:

```
docs/modules/
```

---

# Motion System

Motion and path-based animation modules.

* path
* polypath
* svg-path
* svg-draw
* morph

---

# Physics

Physics-based animation systems.

* spring-presets
* inertia
* drag

---

# Scroll Animation

Modules for scroll-driven animations.

* scroll-driver
* scroll-clock

---

# Colour System

Colour interpolation and palette utilities.

* colour
* colour-spaces
* palette-types

---

# Advanced Easing

Specialized easing utilities.

* rough-ease
* slow-mo
* expo-scale
* wiggle
* custom-bounce

---

# WASM Integrations

Utilities for WebAssembly environments.

* raf-driver
* flip
* split-text
* scroll-smoother
* draggable
* observer

---

# Layout Animation

Modules for FLIP-style layout transitions.

* layout

---

# Gesture Recognition

Platform-agnostic gesture detection.

* gesture

---

# GPU Compute

Hardware-accelerated batch animation.

* gpu

---

# Framework Integrations

Guides for using Spanda with Rust frameworks.

* leptos
* dioxus
* bevy
* tui

Documentation:

```
docs/integrations/
```

---

# API Reference

Full API documentation is automatically generated and available here:

https://docs.rs/spanda

For a written overview of the API:

```
docs/api/full-api.md
```

---

# Roadmap

Future features and planned improvements are documented here:

```
docs/roadmap.md
```

---

# Repository Structure

```
spanda-docs
├ docs
│ ├ getting-started.md
│ ├ installation.md
│ ├ quick-start.md
│ ├ feature-flags.md
│ ├ no-std.md
│ ├ modules/
│ ├ integrations/
│ ├ api/
│ └ roadmap.md
└ README.md
```

---

# Related Projects

Spanda library repository:

https://github.com/aarambh-darshan/spanda

Crate on crates.io:

https://crates.io/crates/spanda

API documentation:

https://docs.rs/spanda

---

# ❤️ Support Spanda

If you find **Spanda** useful, consider supporting development.

GitHub Sponsors
https://github.com/sponsors/aarambh-darshan

Buy Me a Coffee
https://buymeacoffee.com/aarambhdevhub

Your support helps maintain and improve the project.

---

# Contributing

Contributions are welcome.

You can help by:

* improving documentation
* fixing typos
* adding examples
* improving explanations
* suggesting new documentation topics

Please open an issue or pull request.

---

# License

Documentation is licensed under the same terms as the Spanda library.

* MIT License
* Apache License 2.0

---

# Author

Created and maintained by **Aarambh Dev Hub**

GitHub
https://github.com/aarambh-darshan

