---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: rust
  display_name: Rust
  language: rust
---

# Static methods

The *static* methods are mainly used to create
[constructor](https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming))
methods that return instances of the `struct`. By convention the default
[constructor](https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming))
is called `new()`, but we can define others.

In the following example we define a `Window` struct that represents an
application window:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Window {
  x: u16,
  y: u16,
  width: u16,
  height: u16,
}
```

The `new()` constructor takes some arguments to set the fields' values,
and returns a `Window` instance denoted by the `Self` type:

```{code-cell} rust
:class: seq-cont badges border

impl Window {

  fn new(width: u16, height: u16) -> Self {
    Self {
      x: 0,
      y: 0,
      width,
      height,
    }
  }
}
```

Here is an example of usage of the construtor:

```{code-cell} rust
:class: seq-stop badges border

let w = Window::new(200, 80);
(w.x, w.y, w.width, w.height)
```
