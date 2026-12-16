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

(chp-ref-pattern)=
# The ref keyword

The `ref` keyword can be used in place of the `&` operator.

For instance when defining a new variable:

```{code-cell} rust
{
  let a = 10;
  let ref b = a;
  println!("{:?}", (a, b, a == *b));
}
```

If we define a function that takes a reference, we see that we can
pass `b` directly to the function, since it is already a reference:

```{code-cell} rust
{
  let a = 10;
  let ref b = a;

  fn foo(x: &i32) -> i32 {
    *x + 2
  }

  println!("{}", foo(b));
}
```

## Usage with variants

The `ref` keyword is useful when writing match expressions, like in
`if let`. Let us define an `Option` value, and write a match using
the `ref` keyword to make the variable `n` a reference on the
internal value of `a` instead of a copy of the value:

```{code-cell} rust
{
  let a = Some(13);

  fn foo(x: &i32) -> i32 {
    *x + 2
  }

  if let Some(ref n) = a {
    println!("{}", foo(n));
  }
}
```

:::{important} Moving or borrowing in `let Some` pattern
The `let Some(x)` pattern moves the object from the `Some()` into
`x` unless the object implements the `Copy` trait, in which case the
object is copied. If we do *not* want the object to be moved, we use
the `let Some(ref x)` pattern that makes `x` a reference on the
original object into the `Some()`.
:::

## Mutable reference

If we have a mutable `Option` value, we can get a `mutable reference`
on the internal value using `ref` and `mut` together. This allows us
to *modify* the internal value, which we can check afterward:

```{code-cell} rust
{
  let mut b = Some(20);
  if let Some(ref mut n) = b {
    *n += 5;
  }
  println!("{:?}", b);
}
```
