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

(chp-match)=
# Match statement

The [match](https://doc.rust-lang.org/book/ch06-02-match.html) statement
allows to evaluate an *expression* and run *actions* depending on the
obtained value. The value may be tested using:

- A single value.
- A list of choices separated by `|` characters.
- A range.
- A variable name that caches all values.
- The `_`, in order to match anything and ignore the value.

## Basic usage

The most simple usage of `match` is to handle possible integer values.
In the following example we take different actions depending of
integer values taken from an array:

```{code-cell} rust
for i in [-50, 3, 46, 7, 10] {
  match i {
    0..5        => println!("Between 0 and 5 excluded."),
    7 | 13 | 20 => println!("Some number in 7, 13, 20."),
    10          => println!("Exactly 10!"),
    _           => println!("Other value."),
  };
}
```

## As an expression

The `match` statement can be used as an expression, and thus return a
value. In that case, as for an `if`/`else`, all actions must return the
*same type*. Here is an example with float values returned for each
action:

```{code-cell} rust
for i in [-50, 3, 46, 7, 10] {
  let j = match i {
    0..5        => 1.2,
    7 | 13 | 20 => 2.7,
    10          => 3.1,
    _           => 10.6,
  };
  println!("{:?}", (i, j));
}
```

## Missing cases

The `match` statement requires *exhaustivity*. All possible values must
be covered, otherwise the compiler will raise an error:

```{code-cell} rust
:tags: [raises-exception]

let n = 1111;
match n {
  -100..100 => println!("My single case.")
};
```

## Using variables

For each match case, we may set the matched value into a variable that
we can use:

- Inside an additional `if` condition.
- Inside the action part, on the right of `=>`.

For instance, if we define the following function:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

fn double(a: i32) -> i32 {
  2 * a
}
```

We may test its returned values with `match`, and set them into a
variable `n`:

```{code-cell} rust
:class: seq-stop badges border

for i in [-50, 3, 46, 5, 7, 10] {
  match double(i) {
    n if n <= -10      => println!("{n} is <= -10."),
    n @ 0..7           => println!("Between 0 and 7 excluded: {n}."),
    n @ (7 | 13 | 20)  => println!("{n} is in 7, 13, 20."),
    10                 => println!("Exactly 10!"),
    n                  => println!("Other value: {n}."),
  };
}
```
