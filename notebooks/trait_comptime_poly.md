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

(chp-traits-comptime-poly)=
# Compile-time polymorphism with traits

When a type implements a trait, we have the possibility to view this
type as-is, or as the trait it implements. This property is called
*polymorphism*. With *polymorphism* we have access different views of
an object. Each view/trait:

- Restricts the actions we can make with the object, letting us access
  only a *subset* of its methods (i.e.: the ones defined by the trait).
- Allows us to treat in the *same way* all different objects implementing
  this trait.

In this chapter we will look at the *compile-time polymorphism* of
traits. Note that traits can also be used in *runtime polymorphism*,
this aspect is covered in [Runtime polymorphism with traits](#chp-traits-runtime-poly).

## Code example

To illustrate *compile-time polymorphism*, let us redefine the `Surface`
trait we have seen earlier, the `Rectangle` structure and its
implementation of the trait:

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

Using *polymorphism*, our `Rectangle` can be seen as a `Surface` instead
of being seen as a `Rectangle`. We are going to see how.

## Accepting a trait as argument

In *compile-time* polymorphism, a function accepting a trait as a
parameter will be generated multiple times by the compiler: once for
each concrete type used with the function.

To write a function that uses *compile-time* polymorphism, we use the
`impl` keyword to state which trait we require the input argument to
have. Here is a function that accepts *only* objects that implement the
`Surface` trait, and that prints the area of the said object:

```{code-cell} rust
:class: seq-cont badges border

fn print_surface(s: impl Surface) {
  println!("Area is {}.", s.area());
}
```

Let us create a `Rectangle` instance and use it with this function:

```{code-cell} rust
:class: seq-cont badges border

let rect = Rectangle {width: 3.45, height: 10.8};
print_surface(rect);
```

What happens when compiling:

1. The compiler looks at the type of `rect`.
2. It checks if it implements the `Surface` trait.
3. It then generates a version of the `print_surface()` that accepts a
   `Rectangle`.
4. The generated version of `print_surface()` only accesses `s` through
   its `Surface` trait.

The interest of having defined the function with a *trait* as argument,
is that we can use it on *any other type* that implements that trait.
For instance, we can define the following `Circle` structure:

```{code-cell} rust
:class: seq-cont badges border

struct Circle {
  radius: f64,
}
```

And implement the `Surface` trait for it:

```{code-cell} rust
:class: seq-cont badges border

impl Surface for Circle {
  fn area(&self) -> f64 {
    std::f64::consts::PI * self.radius * self.radius
  }
}
```

We can now create a `Circle` instance and call the `print_surface()`
function on it. Again, the compiler will create a version of
`print_surface()` that accepts a `Circle` instance. We will have now
two functions `print_surface()` inside the binary code:

```{code-cell} rust
:class: seq-cont badges border

let circ = Circle {radius: 6.7};
print_surface(circ);
```

:::{important} Memory & performance
The *compile-time* polymorphism scheme generates multiple versions of a
function, leading to an *inflation* in the size of the generated
binary. However, there is *no overhead* when calling the generated
functions. The performance is thus *optimal*.
:::

(chp-impl-two-traits)=
## Two trait arguments

We may take multiple trait arguments in a function as show in the
following example:

```{code-cell} rust
:class: seq-cont badges border

fn total_surface(s1: impl Surface, s2: impl Surface) -> f64 {
  s1.area() + s2.area()
}
```

And we can pass different type of objects to the two arguments:

```{code-cell} rust
:class: seq-cont badges border

let rect = Rectangle {width: 1.24, height: 2.78};
let circ = Circle {radius: 4.9};
total_surface(circ, rect)
```

:::{important} Enforcing identical concrete types
The `impl` notation *does not allow* to enforce that both arguments of
a function are of the *same concrete type*. The only constraint is on
the *required trait*. We will see in [Trait bounds](#chp-trait-bounds),
how enforce such constraint using *generics*.
:::

## Multiple traits

It is possible to have multiple trait bounds on the same argument,
using the `+` sign to link them.

Let us define another trait:

```{code-cell} rust
:class: seq-cont badges border

trait Perimeter {
  fn perimeter(&self) -> f64;
}
```

And implement it for `Rectangle`:

```{code-cell} rust
:class: seq-cont badges border

impl Perimeter for Rectangle {

  fn perimeter(&self) -> f64 {
    2.0 * (self.width +  self.height)
  }
}
```

We can define a function with an argument that is required to implement
the two traits with have defined:

```{code-cell} rust
:class: seq-cont badges border

fn print_info(x: impl Surface + Perimeter) {
  println!("Perimeter = {}, Surface = {}", x.perimeter(), x.area());
}
```

Here is a usage with a `Rectangle` object:

```{code-cell} rust
:class: seq-stop badges border

let rect = Rectangle { width: 1.24, height: 2.78 };
print_info(rect);
```

## Returning a trait

Returning a trait using the *compile-time* keyword `impl` is not of
great interest, because the concrete type depends only the function's
code and will be inferred at compile-time.

*Writing a factory method* with compile-time traits is thus not
possible, as we are going to see in an example.

Let us suppose we have the following structures:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Cat {
}

struct Dog {
}
```

An a trait `Animal`:

```{code-cell} rust
:class: seq-cont badges border

trait Animal {
  fn speak(&self);
}
```

We can implement the trait for both structures:

```{code-cell} rust
:class: seq-cont badges border

impl Animal for Cat {
  fn speak(&self) {
    println!("Meow!");
  }
}

impl Animal for Dog {
  fn speak(&self) {
    println!("Woof!");
  }
}
```

But if we try to write a *factory method* to build either one or the
other, the compiler fails, arguing that only one type can be returned
by the function:

```{code-cell} rust
:class: seq-stop badges border
:tags: [raises-exception]

fn make_animal(dog: bool) -> impl Animal {
  if dog {
    Dog {}
  } else {
    Cat {}
  }
}
```

:::{important} Compile-time keyword impl
The `impl` implies a resolution of the concrete type at compile time.
This means that the compiler replaces it by a concrete type at the
point of usage.
While an `impl` parameter is resolved at the point of usage of the
function, a `impl` return type is resolved at the definition of the
function.
Here the first part of the `if` statement returns a `Dog`, which makes
the compiler decide that `impl Animal` is in fact a `Dog`.
Then the `else` part returns a `Cat`, which comes in contradiction
with the return type fixed to `Dog`.
:::

:::{tip} Runtime polymorphism with traits
The compiler advises us to use `Box<dyn Animal>` instead of `impl
Animal`. This is called runtime polymorphism and will be treated in
[Traits runtime polymorphism](#chp-traits-runtime-poly).
:::
