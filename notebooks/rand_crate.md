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

(chp-rand-crate)=
# rand crate

The [rand](https://crates.io/crates/rand) crate provides several utilities to
generate random numbers. Among them is the `random_range()` function that we
present here.

First we import the function:

```{code-cell} rust
:tags: [remove-cell]

:dep rand = "0.9"
```

```{code-cell} rust
:class: seq-start badges border

use rand::random_range;
```

Here are 10 integers generated from the generic function using a range object to
set the bounds:

```{code-cell} rust
:class: seq-cont badges border

for _ in 0..10 {
  let n: u32 = random_range(1..=20);
  print!("{} ", n);
}
```

The same is possible for float numbers:

```{code-cell} rust
:class: seq-stop badges border

for _ in 0..10 {
  let x: f32 = random_range(0.0..=1.0);
  print!("{} ", x);
}
```
