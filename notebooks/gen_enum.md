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

In the following example we use a parametric type `T` to define a
*generic* enum type to represent colors. The possible levels of grey or
each color component (i.e.: red, green, blue) is stored as a value of the
specified type:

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

To use the `Color<T>` enum type, we must specify what is `T`, for
instance by using the *turbofish* operator `::<>` to fix `T`:

```{code-cell} rust
:class: seq-cont badges border

let c1 = Color::<u8>::Grey(0xa0);
let c2 = Color::<u16>::Grey(0xff00);
let c3 = Color::<u8>::Rgb(0x00, 0xa0, 0x57);
(c1, c2, c3)
```

Note that we may omit the *turbofish* operator, in which case the
compiler will try to *infer* `T`. In the following example, we specify
explicitly that the integer value is a `u8`, so the compiler will set
`T` as `u8`:

```{code-cell} rust
:class: seq-stop badges border

let c1 = Color::Grey(0xa0u8);
c1
```

:::{exercise} Using two parameters in a generic (★☆☆☆☆)
:label: gen-enum
:enumerated: true

Modify the `Color` enum to accept a different type for `Grey` and
`Rgb`.

1. Modify the declaration of `Color` in order to accept to parameters
   `C` and `G` instead of `T`.
2. Use `G` inside the `Grey` variant.
3. Use `C` inside the `Rgb` variant.
4. Create a `u16` `Grey` value.
5. Create a `Rgb` value with `u8` values.
6. Print them.
:::

[see solution](#gen-enum-solution)
