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

(chp-cloning)=
# Cloning

*Non-copyable* types (i.e.: types that do not implement the `Copy`
trait) can however still be *duplicated* in order to keep the
*original* variable and just send a *duplicate* to a function. Instead
of speaking of copies, we speak of *clones*.

The [Clone](https://doc.rust-lang.org/std/clone/trait.Clone.html)
trait (see [Traits chapter](#chp-traits)), when implemented by a type,
allows the *explicit copy* of an object through the use of the
`clone()` method.

Depending on the implementation of the `clone()` method, this operation
may involves:

- A *raw* copy of the memory. The memory zone where the data is stored
  is copied exactly bit by bit, without any knowledge of the data's
  structure.
- A *clever* copy of the data. The knowledge of the data's structure is
  used to achieve an elaborated copy that takes into account:
  - Allocated heap memory.
  - Opened resources (file handles, sockets, ...).
  - Complex structures: lists, trees, graphs, ...
  - Resetting of specific fields that must not be copied.

:::{tip} Copyable objects are clonable
Since the `Copy` trait is a refinement of the `Clone` trait, any
*copyable* object is *clonable*. While an object is copied
*automatically* by the compiler when needed, a clone is done
*explicitly*. If we write a function that takes an object that
implements `Clone` (see
[Compile-time polymorphism with traits](#chp-traits-comptime-poly)),
the function can also accept objects that implement `Copy`, and still
call the `clone()` method on them.
:::

## Clone trait

Most of the time, to make a custom type *clonable*, it is enough to
derive the `Clone` trait, as shown in this new definition of our
`Answer` `enum` example:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Clone, Debug)]
enum Answer {
  No,
  Yes,
}
```

Here is an example in which we clone a variable:

```{code-cell} rust
:class: seq-stop badges border

let mut a = Answer::No;
let b = a.clone();
a = Answer::Yes;
(a, b)
```

:::{note} Copy & Clone relation
The `Copy` trait *specializes* the `Clone` trait (i.e.: it implements
the `clone()` method) by making a raw copy of the memory (memory bytes
copy). The copy has thus no knowledge of the data structure.
:::
