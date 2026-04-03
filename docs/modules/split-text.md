# SplitText

Split text into individual characters and words for staggered animation. Pure-math core works everywhere; optional DOM injection via `wasm-dom`.

## Overview

`SplitText` parses a string into `SplitChar` and `SplitWord` structs, then can generate staggered `Timeline` animations for each character or word. The core splitting is framework-agnostic (no DOM needed). With `wasm-dom`, it can inject `<span>` wrappers into the DOM and detect visual line breaks.

---

## Quick Start

```rust
use spanda::integrations::split_text::SplitText;
use spanda::Easing;

let split = SplitText::from_str("Hello World");

// Stagger characters: opacity 0 → 1, 0.3s each, 0.05s delay between
let timeline = split.stagger_chars(0.0_f32, 1.0, 0.3, 0.05, Easing::EaseOutCubic);

// Stagger words
let timeline = split.stagger_words(0.0_f32, 1.0, 0.4, 0.1, Easing::EaseOutCubic);
```

### Character info

```rust
for ch in split.chars() {
    println!("char '{}' at index {} (word {})", ch.ch, ch.index, ch.word_index);
}
```

### Word info

```rust
for word in split.words() {
    println!("word '{}' at index {} (chars {}..{})",
        word.text, word.index, word.char_start, word.char_end);
}
```

---

## DOM Injection (wasm-dom)

```rust
// Wrap each character in a <span>
split.inject_chars(&parent_element);

// Wrap each word in a <span>
split.inject_words(&parent_element);

// Detect visual lines (call after inject_chars)
let lines = SplitText::detect_lines(&container);
// lines: Vec<Vec<usize>> — groups of char indices per visual line
```

---

## Configuration

SplitText behaviour can be customised via `SplitTextOptions`:

```rust
use spanda::integrations::split_text::{SplitText, SplitTextOptions};

let options = SplitTextOptions {
    word_delimiter: " ".to_string(), // Delimiter for splitting words
    chars_class: "char".to_string(), // CSS class for char spans
    words_class: "word".to_string(), // CSS class for word spans
    lines_class: "line".to_string(), // CSS class for line spans
};

// Initialise with options
let split = SplitText::from_str_with_options("Hello World", options.clone());

// Rebuild an existing split with new options
let new_split = split.rebuild(options);
```

---

## Data Structures

```rust
pub struct SplitChar {
    pub ch: char,          // The character
    pub index: usize,      // Index in full text
    pub word_index: usize, // Which word this belongs to
}

pub struct SplitWord {
    pub text: String,       // The word text
    pub index: usize,       // Word index (0-based)
    pub char_start: usize,  // First character index
    pub char_end: usize,    // Exclusive end character index
}
```

---

## API Reference

| Name | Kind | Signature | Since |
|------|------|-----------|-------|
| `SplitText` | struct | `pub struct SplitText` | 0.8.0 |
| `SplitChar` | struct | `pub struct SplitChar { ch, index, word_index }` | 0.8.0 |
| `SplitWord` | struct | `pub struct SplitWord { text, index, char_start, char_end }` | 0.8.0 |
| `SplitTextOptions` | struct | `pub struct SplitTextOptions { word_delimiter, chars_class, words_class, lines_class }` | 0.9.2 |
| `SplitText::from_str` | fn | `pub fn from_str(text: &str) -> Self` | 0.8.0 |
| `from_str_with_options` | fn | `pub fn from_str_with_options(text: &str, options: SplitTextOptions) -> Self` | 0.9.2 |
| `rebuild` | fn | `pub fn rebuild(&self, options: SplitTextOptions) -> Self` | 0.9.2 |
| `chars` | fn | `pub fn chars(&self) -> &[SplitChar]` | 0.8.0 |
| `words` | fn | `pub fn words(&self) -> &[SplitWord]` | 0.8.0 |
| `char_count` | fn | `pub fn char_count(&self) -> usize` | 0.8.0 |
| `word_count` | fn | `pub fn word_count(&self) -> usize` | 0.8.0 |
| `stagger_chars` | fn | `pub fn stagger_chars<T: Animatable>(&self, from: T, to: T, duration: f32, delay: f32, easing: Easing) -> Timeline` | 0.8.0 |
| `stagger_words` | fn | `pub fn stagger_words<T: Animatable>(&self, from: T, to: T, duration: f32, delay: f32, easing: Easing) -> Timeline` | 0.8.0 |
| `inject_chars` | fn | `pub fn inject_chars(&self, parent: &Element)` | 0.8.0 |
| `inject_words` | fn | `pub fn inject_words(&self, parent: &Element)` | 0.8.0 |
| `detect_lines` | fn | `pub fn detect_lines(container: &Element) -> Vec<Vec<usize>>` | 0.8.0 |
