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

(chp-vec)=
# Vec type

[Vec](https://doc.rust-lang.org/std/vec/struct.Vec.html) is a *generic*
type (see [Generics chapter](#chp-generics) and
[Generic structures](#chp-gen-struct)) for allocating a *growable array*
in the *heap memory*.

We present here the basics of the `Vec` type and some of its methods in
{numref}`tab-vec-methods`.

:::{important} Access to array slice methods
Thanks to [Deref](https://doc.rust-lang.org/std/ops/trait.Deref.html), we
have also access to the methods of the array slice (see
{numref}`tab-slice-methods`) that are applied on the internal stored
array.
:::

:::{list-table} Some methods of Vec
:name: tab-vec-methods
:header-rows: 1
:align: center

* - Method
  - Description
* - `append(other)`
  - Appends another `Vec` object to this one.
* - `clear()`
  - Removes all elements.
* - `dedup()`
  - Removes consecutive repeated elements.
* - `insert(i, v)`
  - Inserts the value `v` at a position `i`.
* - `is_empty()`
  - Returns `true` if the vector contains no elements.
* - `len()`
  - Returns the number of elements.
* - `new()`
  - Creates a new vector.
* - `pop()`
  - Removes the last element and returns it.
* - `push(v)`
  - Appends the value `v`.
* - `remove(i)`
  - Removes an element at position `i`.
* - `resize(sz, v)`
  - Resizes the vector to size `sz`, appending copies of `v` if
    required.
* - `truncate(sz)`
  - Shortens the vector to size `sz`.
:::

## Empty vector

Example of an empty vector of signed bytes:

```{code-cell} rust
let v: Vec<i8> = Vec::new();
v
```

:::{note} new() method
In Rust, `new()` is the usual name for the constructor method of a `struct`.
:::

## Adding elements

Using the `push()` we can add elements one by one:

```{code-cell} rust
let mut v: Vec<i8> = Vec::new();
v.push(10);
v
```

## vec! macro

The [vec!](https://doc.rust-lang.org/std/macro.vec.html) macro allows to
initialize a `Vec` instance with values as it is done with standard
arrays.

The first form of `vec!` takes a list of values:

```{code-cell} rust
let v = vec![1, 2, 3];
v
```

The second form of `vec!` takes a value and a number of repetitions:

```{code-cell} rust
let v = vec![5; 10];
v
```

## Accessing elements by index

We can access individual elements using the indexing operator (`[]`):

```{code-cell} rust
let v = vec![1, 2, 3];
v[1]
```

:::{warning} Indices start at 0
As for *arrays*, the first element of a `vec` is at index `0`.
:::

With this operator, if the index is out of bounds, an unrecoverable error
is raised:

```{code-cell} rust
:tags: [raises-exception]

let v = vec![1, 2, 3];
v[5]
```

## Modifying elements by index

We can modify the values of a mutable vector using the indexing operator:

```{code-cell} rust
let mut v = vec![1, 2, 3];
v[2] = 8;
v
```

## Iterating over elements

Using the `for` statement (see [`for`](#chp-for)), we can iterate over the
elements of a vector:

```{code-cell} rust
let v = vec![1, 2, 3];
for e in &v {
  print!("{e}, ");
}
```

:::{important} Looping on a reference
Taking the reference of `v` (i.e.: `&` character) is essential if we
want to keep accessing `v` after the loop.
This is because, by default, the `for` loop converts the object into an
iterator using the `into_iter()` method (see [Iterators](#chp-iter)) and
thus `moves` it. Taking the reference prevents the `moving` of the
object.
:::

:::{exercise} Iterating over a vector's items (★☆☆☆☆)
:label: vec-iter
:enumerated: true

1. Create a vector of 3 static string slices (`&str`) or `String`
   objects with the following values: `"banana"`, `"strawberry"`,
   `"orange"`.
2. Iterate over the elements of the vector *without moving* them.
3. Inside the iteration loop, put the strings into uppercase before
   printing them, one on each line.
:::

[see solution](#vec-iter-solution)

## Using non-copyable types

### Indexing

When *indexing* a vector of a *non-copyable* type (i.e.: a type that
does not implement the `Copy` trait) using the `[]` operator, the values
have to be moved out of the collection (i.e.: the *ownership* passes
from the collection to the caller).
Hopefully, the compiler forbids this usage of the `[]` operator.

:::{exercise} Two ways of accessing a value by index (★☆☆☆☆)
:label: indexing-vec
:enumerated: true

In the following example, the compiler complains about *moving a value
out of index*:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[derive(Debug)]
struct Point {
  x: f32,
  y: f32,
}

let mut v: Vec<Point> = Vec::new();
v.push(Point { x: 1.0, y: 5.0 });
let a = v[0];
a
```

Try to compile this code and find out what solutions the compiler
suggests.
:::

[see solution](#indexing-vec-solution)

## Vector slices

Slices from a `Vec` object or an
[array](https://doc.rust-lang.org/std/primitive.array.html) have
exactly the same type `&[T]`. This means we can write functions that
accept an array slice, and we will be able to run it on either a vector
or an array. In Rust, functions that need to access a vector or an
array, accept instead a slice in order to be versatile.
Example:

```{code-cell} rust
fn foo(x: &[i16]) {
  println!("Slice received by foo: {:?}", x);
}

let a = [-10i16, 4, 8, -4, 12];
let v = vec![-33i16, 5, -14, 10, 55];
foo(&a[1..3]);
foo(&v[..4]);
```
