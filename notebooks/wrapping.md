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

(chp-wrapping)=
# Wrapping<T>

:::{danger} Draft
:class: readiness-draft

:::

:::{danger} TODO
:class: readiness-todo

Show the usage of `Wrapping<T>`.
:::

```{code-cell} rust
use std::num::Wrapping;

let x = Wrapping(250u8) + Wrapping(10u8);
println!("{}", x.0); // 4
```

(chp-saturating)=
# Saturating<T>

:::{danger} Draft
:class: readiness-draft

:::

:::{danger} TODO
:class: readiness-todo

Show the usage of `Saturating<T>`.
:::

```{code-cell} rust
use std::num::Saturating;

let x = Saturating(250u8) + Saturating(10u8);
println!("{}", x.0); // 255
```
