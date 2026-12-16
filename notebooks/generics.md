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

(chp-generics)=
# Generics

A *generic* type is a type that is defined using one or more *parametric*
types or values. It is not, however, a *real* type, as it not compiled
*as-is*.

For it to be compiled, we need to realize a version of it. This means we
need to fix the parameters.

The Rust's *parametric types* are called *generics*. The *generic*
notation uses the bracket characters `<>` and can be applied to various
language objects: `enum`, `struct`, `trait`, `function`, `method`.

Here is what looks like the definition of a generic function that a
value of type `T` and returns a value of type `T`:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

fn foo<T>(t: T) -> T {
  // ...
}
```
