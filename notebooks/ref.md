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
`if let`.
Let us define a `Point` type:

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
struct Point {
  x: f32,
  y: f32,
}
```

And an enum type that uses it inside a variant:

```{code-cell} rust
:class: seq-cont badges border

#[derive(Debug)]
enum Measure {
  Value(Point),
  Nil,
}
```

```{code-cell} rust
:tags: [remove-cell]
:class: seq-cont badges border

Measure::Nil
```

If we define the following value:

```{code-cell} rust
:class: seq-cont badges border

let a = Measure::Value(Point { x: 1.2, y: 3.5 });
```

And try to access the internal `Point` value using an `if`/`let`
statement as following, the `Point` would be *moved out* from `a`:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

if let Measure::Value(p) = a {
  println!("{p:?}");
}
println!("{a:?}");
```

Instead we use the `ref` keyword to construct a reference onto the
internal `Point` value:

```{code-cell} rust
:class: seq-cont badges border

if let Measure::Value(ref p) = a {
  println!("{p:?}");
}
println!("{a:?}");
```

:::{important} Moving or borrowing in `if`/`let` pattern
The `if let MyVariant(v) = x` pattern moves the value out of `x` into
`v`, unless the object implements the `Copy` trait, in which case the
object is copied. If we do *not* want the object to be moved, we use
the `if let MyVariant(ref v) = x` pattern that makes `v` a reference
on the original object into the `MyVariant()` value.
:::

## Mutable reference

If we have a mutable object value, we can get a `mutable reference`
on the internal value using `ref` and `mut` together. This allows us
to *modify* an internal value:

```{code-cell} rust
:class: seq-stop badges border

let mut b = Measure::Value(Point { x: -3.1, y: 7.4 });
if let Measure::Value(ref mut p) = b {
  p.x += 2.0;
  p.y -= 3.0;
}
println!("{b:?}");
```
