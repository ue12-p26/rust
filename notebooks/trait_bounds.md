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

(chp-trait-bounds)=
# Trait bounds

We have seen that the `impl` notation can be used to define *compile-time
polymorphism* on traits. However this `impl` notation is only a
*shortcut* for a more general notation that uses the *generics*. The
function `print_surface()` we have defined using `impl` is indeed only a
*generic*.

## Compile-time polymorphism using trait bounds

Let us redefine the `Surface` trait and the `Rectangle` structure:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

trait Surface {
  fn area(&self) -> f64;
}

struct Rectangle {
  width: f64,
  height: f64,
}

impl Surface for Rectangle {
  fn area(&self) -> f64 {
    self.width * self.height
  }
}
```

We may have implemented the `print_surface()` method using the
*generic* notation instead as shown in the following example:

```{code-cell} rust
:class: seq-cont badges border

fn print_surface<T: Surface>(s: T) {
  println!("Area is {}.", s.area());
}
```

:::{important} Trait bound
The `: Surface` notation inside the brackets (`<>`) is called a *trait
bound* on the `T` parameter. It requires that the `T` parameter
implements a particular *trait*. The *generic trait bound* notation is
more powerful than the *impl* notation, as we are going to see later,
as it allows to describes more cases.
:::

The function is used in the same way as previously, the compiler being
responsible for generating the right version of the function:

```{code-cell} rust
:class: seq-cont badges border

let rect = Rectangle {width: 3.45, height: 10.8};
print_surface(rect);
```

## Two bound parameters

We have seen in [Two trait arguments](#chp-impl-two-traits), that the
`impl` notation is limited when multiple trait arguments are involved.
The `impl` code we have seen is equivalent to the following *generic*
variant, in which to separate parameter `T` and `U` are used:

```{code-cell} rust
:class: seq-cont badges border

fn total_surface<T: Surface, U: Surface>(s1: T, s2: U) -> f64 {
  s1.area() + s2.area()
}
```

However the *generic* notation allows us also to enforce the
requirement that the two parameters must be of the *same type* and
implement the `Surface` trait, by defining only the parameter `T`:

```{code-cell} rust
:class: seq-cont badges border

fn total_surface_same_type<T: Surface>(s1: T, s2: T) -> f64 {
  s1.area() + s2.area()
}
```

Let us implement a second type in order to check the functions:

```{code-cell} rust
:class: seq-cont badges border

struct Circle {
  radius: f64,
}

impl Surface for Circle {
  fn area(&self) -> f64 {
    std::f64::consts::PI * self.radius * self.radius
  }
}
```

The first function works fine with two objects of different types:

```{code-cell} rust
:class: seq-cont badges border

let rect = Rectangle {width: 1.24, height: 2.78};
let circ = Circle {radius: 4.9};
total_surface(circ, rect)
```

The second function requires two objects of the same type:

```{code-cell} rust
:class: seq-cont badges border

let r1 = Rectangle {width: 1.24, height: 2.78};
let r2 = Rectangle {width: 2.50, height: 4.02};
total_surface_same_type(r1, r2)
```

## Multiple traits

As with the `impl`, it is possible to have multiple trait bounds on the
same argument, using the `+` sign to link them.

Let us define a `Perimeter` trait:

```{code-cell} rust
:class: seq-cont badges border

trait Perimeter {
  fn perimeter(&self) -> f64;
}
```

We then implement it for `Rectangle`:

```{code-cell} rust
:class: seq-cont badges border

impl Perimeter for Rectangle {

  fn perimeter(&self) -> f64 {
    2.0 * (self.width +  self.height)
  }
}
```

We can now write a generic function that define *two trait bounds* on
the same parameter:

```{code-cell} rust
:class: seq-cont badges border

fn print_info<T: Surface + Perimeter>(x: T) {
  println!("Perimeter = {}, Surface = {}", x.perimeter(), x.area());
}
```

Here is a usage on a `Rectangle` object:

```{code-cell} rust
:class: seq-cont badges border

let rect = Rectangle {width: 1.24, height: 2.78};
print_info(rect);
```

## Returning a trait

As we have done with the `impl` notation, we may write a function that
returns a trait. Let us first define a new trait `Homothety` to scale
a figure:

```{code-cell} rust
:class: seq-cont badges border

trait Homothety {
  fn scale(&mut self, factor: f64);
}
```

Then we implement this trait for Rectangle:

```{code-cell} rust
:class: seq-cont badges border

impl Homothety for Rectangle {
  fn scale(&mut self, factor: f64) {
    self.width *= factor;
    self.height *= factor;
  }
}
```

And we define a function `double()` that takes an object and double its
size. It then returns the modified object:

```{code-cell} rust
:class: seq-cont badges border

fn double<T: Homothety + Surface + Perimeter>(mut s: T) -> T {
  s.scale(2.0);
  s
}
```

Here is an example of usage with a `Rectangle` object:

```{code-cell} rust
:class: seq-stop badges border

let rect = Rectangle { width: 1.24, height: 2.78 };
let s = double(rect);
print_info(s);
```

:::{exercise} Travel time (★★☆☆☆)
:label: travel-time
:enumerated: true

We want to compute the travel time of various vehicles on different
roads, using only one computing function.

1. Implement a trait `Vehicle` that declares a method `average_speed()`.
   It will return the average speed of a vehicle.
2. Implement a struct `Bike` that has as field for its speed.
3. Implement a struct `Car` that has as field for its speed.
4. Implement a trait `Road` that declares two methods:
   - `length()` that returns the length of the road.
   - `speed_limit()` that returns the maximum speed allowed.
5. Implement a struct `Street` that has a field for its length and
   another for its speed limit.
6. Implement a function `compute_travel_time()` that takes a vehicle and
   a road as arguments. Make it computes and returns the time of
   travel, taking into account the speed limit.
7. Define two instances of `Street`.
8. Define an instance of `Bike`.
9. Define an instance of `Car`.
10. Use the function `compute_travel_time()` on the two couples.
:::

[see solution](#travel-time-solution)
