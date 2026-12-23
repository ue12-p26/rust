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

(chp-mod-kwd)=
# Mod keyword

## Defining a module

A module can be defined by using the
[mod](https://doc.rust-lang.org/std/keyword.mod.html) keyword
followed by the name of the module and a block of code:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

mod math {
  pub fn add(a: i16, b: i16) -> i16 {
    a + b
  }
}
```

:::{important} pub keyword
Note the use of the `pub` keyword in order to *publish* (synonym:
*export*) the `add()` function. Without it, the `add()` would not be
usable outside the `math` module.
:::

The `add()` function is accessed by using the *module's name* and the
namespace operator `::`, followed by the function's name:

```{code-cell} rust
:class: seq-stop badges border

math::add(2, 6)
```

## Private items

If we remove the `pub` keyword, the function is kept hidden: trying to
use `math::add()` from outside the module raises a compile-time
error, as the item is considered *private*:

```{code-cell} rust
:tags: [raises-exception]

mod math {
  fn add(a: i16, b: i16) -> i16 {
    a + b
  }
}

math::add(2, 6)
```
