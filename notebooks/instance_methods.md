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

# Instance methods

The *instance* methods are applied onto an existing object. Inside the
header and the body of the method, the *current instance* on which the
method is called is represented by the `self` keyword.

Let us return to our `Window` example:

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

We can write an *instance* method named `size()` for `Window` that
computes the area:

```{code-cell} rust
:class: seq-cont badges border

impl Window {

  fn size(&self) -> u16 {
    self.width * self.height
  }
}
```

We create a new instance of the `Window` type:

```{code-cell} rust
:class: seq-cont badges border

let w = Window::new(200, 80);
```

```{code-cell} rust
:tags: [remove-cell]

(w.x, w.y)
```

Here is how to call the `size()` method onto the instance `w`:

```{code-cell} rust
:class: seq-stop badges border

w.size()
```

:::{exercise} Point distance (★★☆☆☆)
:label: point-dist
:enumerated: true

1. Write a structure `Point` that represents a point inside an 2D grid
   of integer numbers. Use `i32` integers.
2. Implement a constructor `new()` that builds a `Point` instance.
3. Implement a `distance()` method that computes the
   [ℓ¹ norm](https://en.wikipedia.org/wiki/Norm_(mathematics)#Taxicab_norm_or_Manhattan_norm)
   (see also
   [Taxicab geometry (or Manhattan geometry)](https://en.wikipedia.org/wiki/Taxicab_geometry))
   between two points.
4. Use the `new()` constructor to create two point instances `p1` and
   `p2`.
5. Use the `distance()` method to compute and display the distance
   between `p1` and `p2`.
:::

[see solution](#point-dist-solution)
