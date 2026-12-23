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

(chp-copy-custom)=
# Copy of a custom type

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
