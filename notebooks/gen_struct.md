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

(chp-gen-struct)=
# Generic structures

*Structures* also can be generic. The *parametric type*, usually called
`T`, must be used with at least one *field*.

## Defining a generic structure

Here is the definition of a `Point` structure for a cartesian point:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Point<T> {
  x: T,
  y: T,
}
```

This `Point` structure may be generated for any type `T`.

Here we generate the `Point` structure for 32-bit signed integers:

```{code-cell} rust
:class: seq-cont badges border

let p = Point { x: 5, y: 10 };
```

Now we generate the `Point` structure for 64-bit floats:

```{code-cell} rust
:class: seq-cont badges border

let p1 = Point { x: 1.0, y: 4.0 };
```

The way we have defined the `struct` makes possible to use a string
type, or any other type:

```{code-cell} rust
:class: seq-cont badges border

let _p = Point { x: "abc", y: "def" };
```

## Defining methods

When defining methods for a generic struct, the `impl` statement must
list the *generic parameters* with their eventual constraints (i.e.:
trait bounds, see [Trait bounds](#chp-trait-bounds)).

Here we define two methods `x()` and `y()` in order to retrieve the two
coordinates:

```{code-cell} rust
:class: seq-cont badges border

impl<T> Point<T> {

  pub fn x(&self) -> &T {
    &self.x
  }

  pub fn y(&self) -> &T {
    &self.y
  }
}
```

And we use them to print the coordinates of the point `p`:

```{code-cell} rust
:class: seq-stop badges border

println!("p=({},{})", p.x(), p.y());
```

## Using trait bounds

If we restrict `T` to floating point types (`f32` and `f64`) using the
`num-traits` library, we can define functions that use floating point
operations in general, whatever the float type. See
[Bounding a generic method](#chp-bound-gen-method) about *trait
bounding* for generic methods. For instance we can implement a
`distance()` method that computes the distance between the current
point and another. To do this we bound `T` to the trait `Float`. This
example requires the external `num_traits` crate, which is not
available in this notebook's kernel, so it is shown but not executed:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use num_traits::Float;

impl<T: Float> Point<T> {

  pub fn distance(&self, other: &Self) -> T {
    let a = self.x - other.x;
    let b = self.y - other.y;
    (a * a + b * b).sqrt()
  }
}
```

Here is an example in which we compute the distance between two points
`p1` and `p2`:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

let p2 = Point { x: 6.5, y: 11.0 };
println!("Distance between p1 and p2: {}", p1.distance(&p2));
```

We may also have used the `Float` *trait bound* when defining the
structure, this would have forbid any instance of the `Point` *generic
structure* that do not use a *float* type. This example requires the
external `num_traits` crate, which is not available in this notebook's
kernel, so it is shown but not executed:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use num_traits::Float;

struct Point<T: Float> {
  x: T,
  y: T,
}

let p = Point { x: 1, y: 4 };
(p.x, p.y)
```

:::{exercise} Integer wrapper (★★☆☆☆)
:label: int-wrapper
:enumerated: true

We want to define a struct that is a wrapper around primitive integer
types, and provide custom methods on them:

1. Define a generic struct `MyInt` that takes a parameter T for integer
   types only (see `PrimInt` in library `num-traits`).
2. Create the `new()` constructor.
3. Implement the access method `value()` that returns the stored
   integer value.
4. Implement a method `doubled()` that returns the double of the stored
   value.
5. Implement a method `is_power_of_two()` that returns `true` if the
   stored value is a power of 2 (see `PrimInt` methods).
6. Test the `struct` with numbers `20` and `32`, and print the returned
   values of methods `value()`, `doubled()` and `is_power_of_two()`.
:::

[see solution](#int-wrapper-solution)
