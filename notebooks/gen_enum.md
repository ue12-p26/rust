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

(chp-gen-enum)=
# Generic enum

In the following color enum type, we use a parametric type `T` to
define a *generic* to let the choice of precision in intensity.
One value is used for the intensity of the `Grey` variant, while three
`T` (red, green, blue) values are used for the `Rgb` variant:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
enum Color<T> {
  Grey(T),
  Rgb(T, T, T),
}
```

### The turbofish operator

`::<>` allows us to specify explicitly type `T`:

```{code-cell} rust
:class: seq-cont badges border

let c1 = Color::<u8>::Grey(0xa0);
let c2 = Color::<u16>::Grey(0xff00);
let c3 = Color::<u8>::Rgb(0x00, 0xa0, 0x57);
(c1, c2, c3)
```

### We may omit the *turbofish* operator

In which case the compiler will try to *infer* `T`. In the following
example, we specify explicitly that the integer value is a `u8`, so
the compiler will set `T` as `u8`:

```{code-cell} rust
:class: seq-stop badges border

let c1 = Color::Grey(0xa0u8);
c1
```
