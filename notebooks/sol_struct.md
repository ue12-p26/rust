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

# Struct exercises

## Point distance

:::{solution} point-dist
:label: point-dist-solution
:::

The `Point` structure has two fields `x` and `y`:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Point {
  x: i32,
  y: i32,
}
```

The `new()` constructor takes the two values for `x` and `y`:

```{code-cell} rust
:class: seq-cont badges border

impl Point {

  fn new(x: i32, y: i32) -> Self {
    Self { x, y }
  }
}
```

The `distance()` method takes references on both `self` and another
instance (`other`):

```{code-cell} rust
:class: seq-cont badges border

impl Point {
  fn distance(&self, other: &Point) -> i32 {
    let dx = self.x - other.x;
    let dy = self.y - other.y;
    (if dx < 0 {-dx} else {dx}) + (if dy < 0 {-dy} else {dy})
  }
}
```

Here is a call to `distance()` on an example of instance:

```{code-cell} rust
:class: seq-stop badges border

let p1 = Point::new(-10, 20);
let p2 = Point::new(5, 1);
p1.distance(&p2)
```

## Terminal

:::{solution} terminal
:label: terminal-solution
:::

Here is a possible structure for modelling a computer terminal:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
struct Term {
  width: u16,
  height: u16,
  bg: u8,
  fg: u8,
}
```

We implement the `new()` constructor:

```{code-cell} rust
:class: seq-cont badges border

impl Term {

  fn new(width: u16, height: u16) -> Self {
    Self {
      width,
      height,
      bg: 0,
      fg: 15,
    }
  }
}
```

The getter methods:

```{code-cell} rust
:class: seq-cont badges border

impl Term {

  fn width(&self) -> u16 {
    self.width
  }

  fn height(&self) -> u16 {
    self.height
  }
}
```

The builder setter methods for the colors:

```{code-cell} rust
:class: seq-cont badges border

impl Term {

  fn with_bg(mut self, c: u8) -> Self {
    self.bg = c;
    self
  }

  fn with_fg(mut self, c: u8) -> Self {
    self.fg = c;
    self
  }
}
```

The setter methods:

```{code-cell} rust
:class: seq-cont badges border

impl Term {

  fn set_width(&mut self, width: u16) {
    self.width = width;
  }

  fn set_height(&mut self, height: u16) {
    self.height = height;
  }
}
```

An example of a `Term` instance:

```{code-cell} rust
:class: seq-cont badges border

let mut term = Term::new(80, 60).with_fg(11).with_bg(12);
```

Here the content of the instance:

```{code-cell} rust
:class: seq-cont badges border

term
```

We can change the width and the height:

```{code-cell} rust
:class: seq-cont badges border

term.set_width(100);
term.set_height(80);
```

And use the getter methods to access the values:

```{code-cell} rust
:class: seq-stop badges border

(term.width(), term.height())
```
