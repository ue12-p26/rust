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

# Borrowing

The second principle of memory in Rust is *borrowing*. Instead of
giving the *ownership* of a value to another variable or a function,
we let the variable or the function *borrow* the value.

The *borrowing* is done through a *reference* to the value. We may
give:

- Either one or more *immutable* references to other parts of our code.
- Or only one *mutable* reference to another part of our code.

## Defining a reference

To create a reference we use the `&` operator:

```{code-cell} rust
{
  let a = 16;
  let b = &a;
  println!("a={a}, b={b}");
}
```

:::{note} Reference interpretation
Even if `b` is a reference, printing it prints `a`'s value. This is
because the compiler interprets here that we do not want the reference
itself, but the value it references. Thus, in this context, `b` is
*dereferenced* and `a`'s value is printed.
:::

## Passing a reference

When passing a value by reference to a function, we need to declare the
reference both in the function *definition* and the function *call*:

```{code-cell} rust
fn foo(x: &i32) {
  println!("{x}");
}

let a = 16;
foo(&a);
```

(chp-deref-op)=
## Dereferencing

In our previous examples, the compiler has automatically *dereferenced*
the reference variables. This is because the *context* in which we
used the reference variable required the referenced value, not the
reference itself.

In *other contexts*, the compiler cannot decide to dereference. For
instance, in the following example, the equality test cannot compile
because `a` is a `i32`, while `b` is a `&i32`, and there is no
definition of an equality operator that takes two such values.
Moreover, the compiler cannot decide to dereference `b`, since it does
not know if we want to compare the values or the references:

```{code-cell} rust
:tags: [raises-exception]

let a = 16;
let b = &a;
16 == b
```

The compiler gives us the solution to make it work in order to compare
the values. We need to use the dereferencing operator `*` that will
convert back the `&i32` into a `i32`:

```{code-cell} rust
{
  let a = 16;
  let b = &a;
  println!("{}", 16 == *b);
}
```

:::{important} References as pointers
A reference is a type of
[pointer](https://en.wikipedia.org/wiki/Pointer_(computer_programming)).
In our example, `b` contains a reference to the value of the `a`
variable in memory:

```text
    ┌────────────────┐         ┌────────┐
    │ b (0xa413b...) │────────>│ a (16) │
    └────────────────┘         └────────┘
```

Memory on a computer is divided in *byte cells*, each having a
[memory address](https://en.wikipedia.org/wiki/Memory_address) (i.e.:
an integer number). The numeric value of a memory address is stored as
a [word](#chp-word) (`usize` in Rust). In our case the `b` variable
stores a `usize` value that is the memory address of the `a` variable
in memory.
:::

The type of `b` is thus a *reference on an integer*, but it is also a
regular variable. As a consequence, we can also make a reference on
`b`. Let us define `c` a variable that is a reference on `b`:

```text
    ┌────────────────┐         ┌────────────────┐         ┌────────┐
    │ c (0x9c1f7...) │────────>│ b (0xa413b...) │────────>│ a (16) │
    └────────────────┘         └────────────────┘         └────────┘
```

To test `c` against `b` we need to *dereference* it. To test `c`
against `a`'s value we need to *dereference* it *twice*:

```{code-cell} rust
{
  let a = 16;
  let b = &a;
  let c = &b;
  println!("{}", b == *c);
  println!("{}", 16 == **c);
}
```

## Mutable reference

If a variable is *mutable*, we may define a *mutable* reference on it
in order to be able to modify the value:

```{code-cell} rust
{
  let mut a = 16;
  let b = &mut a;
  *b = 20;
  println!("{b}");
}
```

:::{note} Dereferencing
The `*` operator is used to dereference `b` and access the `a`
variable.
:::

When passing a *mutable* reference to a function, both references, in
the function *call* and in the function definition, must be declared
*mutable*:

```{code-cell} rust
fn foo(n: &mut i32) {
  *n += 100;
}

let mut a = 13;
foo(&mut a);
a
```

## Borrowing blocks moving

In the same way *borrowing* blocks modifications on a *mutable*
variable, it blocks also the *moving* of *ownership*.

In the following example, `a` cannot be moved, because the reference
`b` is still alive:

```{code-cell} rust
:tags: [raises-exception]

#[derive(Debug)]
enum Answer {
  Yes,
  No,
}

let a = Answer::Yes;
let b = &a;
let c = a; // Attempt to move a
(b, c)
```
