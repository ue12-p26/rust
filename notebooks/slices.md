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

(chp-slices)=
# Slices

A *slice* is a *reference* to a part of an
[array](https://doc.rust-lang.org/std/primitive.array.html)-like
structure.
*Slices* (a.k.a. *array slices*) are essential to manipulate arrays or
part of arrays at *runtime*. They are a type of *fat pointer* that
transport a *size* attached to the *pointer*.

:::{important} The type of a slice
The type of a *slice* is `&[T]`. `[T]` is itself the type of an array of
type `T`. It has an unknown size, hence it is not usable as such. Real
arrays are of type `[T,N]` where `N` is the size, known at *compile time*.
The `&[T]` type, on the other hand, is a reference on an array of type `T`
whose size is known at *runtime*. For people used to C-type languages,
`&str` is a *fat pointer* that stores a pointer to the start of the
array-like object and a length. See {numref}`tab-array-slice-types` for a
sum-up of those three types.
:::

:::{list-table} Array and slice types
:name: tab-array-slice-types
:header-rows: 1
:align: center

* - Type
  - Description
* - `[T,N]`
  - An array of `T` elements, of fixed size `N` known at *compile-time*.
    Stored on the stack.
* - `[T]`
  - An array of `T` elements, of unknown size. This type is never used
    as-is.
* - `&[T]`
  - A slice: a reference on part of an array of `T` elements, of size
    known at *runtime*. The referenced array may be stored anywhere.
:::

*Slices* are constructed using the *reference* operator `&`, the array
descriptor `[]` and a range (`..` operator). The range (see
[Ranges](#chp-ranges)) describes the part of the array-like object to
reference. Here are some examples of slices of the same object `a`:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

&a[0..2]; // From start to index 2 excluded.
&a[..=2]; // From start to index 2 included.
&a[2..];  // From index 2 to end.
&a[2..2]; // Empty slice.
&a[..];   // All elements.
```

## Constructing array slices

Array slices have type `&[T]`, and can be constructed from any array using
the *ampersand* operator and a range. Here are some examples of array
slices:

```{code-cell} rust
let a = [-10i16, 4, 8, -4, 12];
println!("Slice [1..3]: {:?}", &a[1..3]);
println!("Slice [3..3]: {:?}", &a[3..3]);
println!("Slice [2..]:  {:?}", &a[2..]);
println!("Slice [..2]:  {:?}", &a[..2]);
println!("Slice [..]:   {:?}", &a[..]);
```

## Using array slices in functions

Let us suppose we would like to run the same process on various arrays
of the same type but of different sizes. Here are examples of such
arrays we would like to process:

```{code-cell} rust
:class: seq-start badges border

let a = [2, -1, 4];
let b = [9, 2];
let c = [15, -8, 6, 3, 20];
```

Each array having a *different size*, we have to write a *different
function* for each array:

```{code-cell} rust
:class: seq-cont badges border

fn sum_2(arr: &[i32;2]) -> i32 {
  let mut s = 0;
  for n in arr { s += n }
  s
}

fn sum_3(arr: &[i32;3]) -> i32 {
  let mut s = 0;
  for n in arr { s += n }
  s
}

fn sum_5(arr: &[i32;5]) -> i32 {
  let mut s = 0;
  for n in arr { s += n }
  s
}
```

We use each dedicated function with the right array size:

```{code-cell} rust
:class: seq-cont badges border

(sum_3(&a), sum_2(&b), sum_5(&c))
```

Fortunately, the *array slice* allows us to write *one single
function* that accept a slice whose size is only known at *runtime*:

```{code-cell} rust
:class: seq-cont badges border

fn sum(arr: &[i32]) -> i32 {
  let mut s = 0;
  for n in arr {
    s += n
  }
  s
}
```

Here are the usage of the `sum()` function with the three arrays:

```{code-cell} rust
:class: seq-stop badges border

(sum(&a[..]), sum(&b[..]), sum(&c[..]))
```

## Slice methods

Many very useful general methods are available for slices. See
{numref}`tab-slice-methods` for a list of them and
[slice](https://doc.rust-lang.org/std/primitive.slice.html) for the full
list.

:::{list-table} Some methods of slice
:name: tab-slice-methods
:header-rows: 1
:align: center

* - Method
  - Description
* - `contains(x)`
  - Returns `true` if the element `x` is inside the slice.
* - `ends_with(sub_slice)`
  - Test the end of the slice.
* - `get(range)`
  - Get a slice of the slice.
* - `get_mut(range)`
  - Get a mutable slice of the slice.
* - `len()`
  - Return the length of the `str` object (i.e.: the number of elements).
* - `repeat(n)`
  - Build a new slice by repeating the slice n times.
* - `split(predicate)`
  - Split a slice in sub-slices, using a predicate function to know where
    to cut.
* - `starts_with(sub_slice)`
  - Test if a string starts with a pattern.
:::
