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

(chp-tuple-struct)=
# Tuple struct

In *tuple structs*, the fields are *not* named but *indexed*.

As an example, here is a `Rgb` tuple struct that defines an RGB color
on 8-bit values. The declaration uses parenthesis instead of curly
braces:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Rgb(u8, u8, u8);
```

For defining an instance we use also parenthesis and specify the values
in the order of definition:

```{code-cell} rust
:class: seq-cont badges border

let yellow = Rgb(0xff, 0xff, 0);
```

To access values from an instance, we use integer *indices*:

```{code-cell} rust
:class: seq-stop badges border

println!("red={}, green={}, blue={}", yellow.0, yellow.1, yellow.2);
```

:::{danger} Ambiguity
The `Rgb` example is quite safe, since we expect the three values to be
in the order Red, Green, Blue. We must, though, be careful of not
defining a *tuple struct* whose values would be ambiguous. In the
following example, we use a *tuple struct* to represent a rectangle
with its width and height. The ambiguity between the width and the
height is likely to introduce bugs in our code:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Rect(f64, f64); // (width, height)
let r1 = Rect(3.5, 10.64);
```

The risk is high, that at some point someone gets confused and write
something like the following line:

```{code-cell} rust
:class: seq-stop badges border

let (height, width) = (r1.0, r1.1);
println!("height={height}, width={width}");
```
:::

:::{note} Examples of tuple structs
For an example of a tuple struct see `Reverse<T>`, in
[Reverse<T>](#chp-reverse), that allows to flip the ordering of a
type. See also `Wrapping<T>` or `Saturating<T>`, in
[Wrapping<T>](#chp-wrapping) and [Saturating<T>](#chp-saturating),
that allow to control the behaviour of integer operations in case of
overflow.
:::
