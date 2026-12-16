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

(chp-copying)=
# Copying

## Copyable types

In order to be *copyable*, a type must:

- Implement the [Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html)
  trait (see [Traits chapter](#chp-traits) about traits).
- *NOT* require any form of *resource management*: heap memory, file
  handles, locks, etc.

All built-in types implement `Copy`:

- All integer types: `i8`, `i16`, `i32`, `i64`, `i128`, `isize`, `u8`,
  `u16`, `u32`, `u64`, `u128`, `usize`.
- All floating-point types: `f32`, `f64`.
- The boolean type: `bool`.
- The character type: `char`.

Base composite types *automatically* implement `Copy` if all their
elements implement `Copy`:

- A [tuple](https://doc.rust-lang.org/std/primitive.tuple.html)
  implements `Copy` if all its fields implement `Copy` (e.g.:
  `(i32, bool)`).
- An [array](https://doc.rust-lang.org/std/primitive.array.html)
  implements `Copy` if its element type implements `Copy` (e.g.:
  `[i32; 5]`).

## Copy of a custom type

A [struct](https://doc.rust-lang.org/std/keyword.struct.html) or an
[enum](https://doc.rust-lang.org/std/keyword.enum.html) can also
implement `Copy`, if all its fields implement `Copy`. We do it by
using the
[derive](https://doc.rust-lang.org/reference/attributes/derive.html)
attribute. In the following example, the `Point` type has two integer
fields. It can thus be defined as *copyable*:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Copy, Clone, Debug)]
enum Answer {
  Yes,
  No,
}
```

:::{important} Marker trait
The `Copy` trait is only a *marker trait*. It does not define any
method. It is used as a *marker* by the compiler to know when an
object/value can be *bitwise* copied or not. The `Clone` trait is
*compulsory* here, because the `Copy` trait requires to provide also
the `clone()` method. The `Copy` trait is itself a refinement of the
`Clone` trait. We will see the `Clone` trait in [Cloning](#chp-cloning).
:::

The following object:

```{code-cell} rust
:class: seq-cont badges border

let a = Answer::No;
```

Is automatically copied when passing it:

```{code-cell} rust
:class: seq-cont badges border

let b = a;
```

After that, both `a` and `b` are available:

```{code-cell} rust
:class: seq-stop badges border

(a, b)
```

:::{danger} Copy of large objects
Large *copyable* objects, like arrays, should *not* be passed in
*ownership* mode, since they will be copied and thus will double the
memory usage on the *stack*. The copy operation *consumes memory and
processing time*.
:::
