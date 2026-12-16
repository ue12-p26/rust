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

(chp-match-enum)=
# Matching variants

The `match` statement is often used on `enum` values or variants. Match
cases can extract data stored inside the variants.

Here is an `enum` type `Color` that defines two variants. One for grey
levels, and another for RGB colors:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

enum Color {
  Grey(u8),
  Rgb(u8, u8, u8),
}
```

The following `match` statement extracts variants' data in both cases:

```{code-cell} rust
:class: seq-stop badges border

for c in [Color::Grey(99), Color::Rgb(10, 30, 60)] {
  match c {
    Color::Grey(n)    => println!("Grey level {n}."),
    Color::Rgb(r,g,b) => println!("RGB color ({r}, {g}, {b})."),
  }
}
```

:::{exercise} Shapes area (★★☆☆☆)
:label: shapes-area
:enumerated: true

1. Implement an `enum` named `Shape` that can represent a disk, a
   square, a rectangle and a triangle as *variants*.
2. Each variant must take the necessary parameters to compute the area
   of the shape (radius, side lengths, height).
3. Write a function `area()` that takes a `Shape`, then compute and
   return the area. The `PI` constant can be found in
   [std::f32::consts](https://doc.rust-lang.org/std/f32/consts/index.html)
   and
   [std::f64::consts](https://doc.rust-lang.org/std/f64/consts/index.html).
4. Test the computing of the area on the 4 different shapes and print
   each result.
:::

[see solution](#shapes-area-solution)
