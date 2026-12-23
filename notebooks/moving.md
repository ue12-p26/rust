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

(chp-moving)=
# Moving of non-copyable types

Every type that *cannot be copied* is *moved*. In particular, any
*custom type* (e.g.: `struct`, `enum`) for which we do not implement
`Copy` is moved. Most of *custom types* do not implement the `Copy`
trait.

### The first reason

Is because they do not need it. A `Clone` implementation and the
*explicit* use of `clone()` is often enough to handle a custom type.

### The second reason

Is that some custom types *cannot* implement `Copy`, for any of the
following reasons:

- The custom contains at least one field/type that does not implement
  the `Copy` trait.
- The custom type is too big.
- The custom type needs to free resources (heap memory, file handle,
  ...).

Let us create a *non-copyable* custom enum to illustrate *moving*:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
enum Answer {
  Maybe,
  No,
  Yes,
}
```

## Passing a value

When its value is moved, a variable loses the ownership and cannot be
used anymore.

In the following example, `a` cannot be used anymore once its value is
passed to `b`:

```{code-cell} rust
:class: seq-stop badges border
:tags: [raises-exception]

let a = Answer::Maybe;
let b = a;
(a, b)
```

:::{important} Move or copy?
A value is *moved* by the compiler when it cannot be *copied*.
:::

## Passing to a function

The same copy/move mechanism applies when passing values to functions.

Let us take our `enum` example again:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
enum Answer {
  Maybe,
  No,
  Yes,
}
```

And we define also a function that accepts an `Answer`:

```{code-cell} rust
:class: seq-cont badges border

fn process_answer(ans: Answer) {
  println!("The answer is {ans:?}");
}
```

In the following example, the variable `a` is *moved* into function
`process_answer()`:

```{code-cell} rust
:class: seq-stop badges border

for a in [Answer::Yes, Answer::No, Answer::Maybe] {
  process_answer(a);
  // The variable `a` is not accessible after giving it to `process_answer()`.
}
```

What happens is the following:

- Ownership of `a` is passed to `process_answer()` (i.e.: the value is
  *moved*) as `a` does not have the `Copy` trait. At *runtime*, `a` is
  *bitwise copied* into the stack of the callee.
- `a` is dropped at the end of `process_answer()`.
- `a` is no more valid inside the scope after the call to
  `process_answer()`. At *compile time*, `a` is marked as *invalid*
  inside the caller.
