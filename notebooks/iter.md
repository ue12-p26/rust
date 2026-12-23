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

(chp-iter)=
# Iterators

:::{danger} Draft
:class: readiness-draft

:::

:::{danger} TODO
:class: readiness-todo

Write iterator explanations.
:::

:::{danger} TODO
:class: readiness-todo

Explain difference between `iter()` and `into_iter()` in for instance
`Vec<T>`.
:::

The [Iterator](https://doc.rust-lang.org/std/iter/trait.Iterator.html)
trait ......

:::{danger} TODO
:class: readiness-todo

Explain that the `for` loop calls `into_iter()` on the object.
:::

```{code-cell} rust
:tags: [raises-exception]

let v = vec![1, 2, 3];
for e in v {
  print!("{e}, ");
}
v
```

The same can be done by obtaining an iterator explicitly using the
`into_iter()` method. The `Iterator` object can then be iterated over
thanks to the `next()` method, which returns an `Option<T>`:

```{code-cell} rust
let v = vec![1, 2, 3];
let mut i = v.into_iter(); // v is moved (see the warning below)
while let Some(e) = i.next() {
  print!("{e}, ");
}
```

When using a `loop` to iterate over a vector's elements, be aware that
the `Vector` type does not implement the `Copy` trait. As a
consequence, a call to `into_iter()` will move the elements of the
vector into the newly created iterator.

To loop onto the elements of a vector without moving them, we need to
call `into_iter()` onto a slice (see [Slices](#chp-slices)) of the
vector (`&v`):

```{code-cell} rust
let v = vec![1, 2, 3];
for e in &v {
  println!("{e}");
}
println!("v is still accessible: {v:?}");
```

In the following example, `v` is moved and thus no more accessible
after the `for` loop:

```{code-cell} rust
:tags: [raises-exception]

let v = vec![1, 2, 3];
for e in v {
  print!("{e}, ");
}
v
```

:::{list-table} Some methods of the `Iterator` trait
:name: tab-iter-methods
:header-rows: 1
:align: center

* - Method
  - Description
* - `all(f)`
  - Test if all elements satisfy the predicate `f()`.
* - `any(f)`
  - Test if any element satisfies the predicate `f()`.
* - `chain(other)`
  - Construct a new `Iterator` made of the two iterators in sequence.
* - `collect()`
  - Transform the iterator into a collection.
* - `count()`
  - Consume the iterator and return the number of iterations.
* - `cycle()`
  - Repeat endlessly.
* - `enumerate()`
  - Create a new `Iterator` of pairs `(index, element)`.
* - `filter(f)`
  - Create a new `Iterator` that filters elements according to the
    closure `f()`.
* - `for_each(f)`
  - Call the closure `f()` on each element.
* - `map(f)`
  - Create a new `Iterator` that applies a closure `f` onto each
    element.
* - `max()`
  - Return the max element.
* - `min()`
  - Return the min element.
* - `product()`
  - Multiply all elements.
* - `reduce(f)`
  - Reduce the elements using the reducing operator `f()`.
* - `rev()`
  - Reverse the iterator.
* - `skip(n)`
  - Skip the `n` first elements.
* - `step_by(n)`
  - Step by the given amount.
* - `sum()`
  - Sum the elements.
* - `take(n)`
  - Yield only the `n` first elements.
* - `unzip()`
  - Convert an iterator of pairs into a pair of containers.
* - `zip(other)`
  - Zip two iterators into an iterator of pairs.
:::

## Custom iterator

:::{danger} TODO
:class: readiness-todo

Show how to implement the `Iterator` trait for a `struct`, an `enum`.
:::
