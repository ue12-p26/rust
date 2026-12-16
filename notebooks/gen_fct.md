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

# Generic functions

Functions can also be generic. The declaration of a *generic* function
is similar to generic enums and generic structs.

## Definition

The following example takes a single parameter `T` and uses it to
define its single argument as an array slice of `T`s:

```{code-cell} rust
fn get_length<T>(v: &[T]) -> usize {
  v.len()
}
```

We can run it on any array:

```{code-cell} rust
let arr = [16, -10, 120];
get_length(&arr)
```

## Trait bound

Putting a constaint on `T` allows us to define some required
*abilities* and thus use special operators on methods on `T`.
The following example needs the `T` type to be compared using the `>`
operator. This implies that `T` must implement the `PartialOrd` trait.
The function returns the highest element in an array of any type `T`:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

use std::cmp::PartialOrd;

fn largest<T: PartialOrd>(arr: &[T]) -> &T {
  let mut largest = &arr[0];

  for item in arr {
    if item > largest {
      largest = item;
    }
  }

  largest
}
```

We apply the function first on a list of integers:

```{code-cell} rust
:class: seq-cont badges border

{
  let number_list = vec![34, 50, 25, 100, 65];
  let result = largest(&number_list);
  println!("The largest number is {result}");
}
```

:::{important} Type inference
When calling `largest()`, we did not precise the parameter `T`.
This is because the compiler used type inference to deduce `T` from the
type of `number_list`. `number_list` itself had its type deduced the
line before when using `vec![]` to set it, by looking at the integer
values, which themselves were set to `i32` type, as it is the *default*
integer type for Rust.
:::

We can also apply it on a list of characters:

```{code-cell} rust
:class: seq-stop badges border

{
  let char_list = vec!['y', 'm', 'a', 'q'];
  let result = largest(&char_list);
  println!("The largest char is {result}");
}
```

## Constant parameter

Here is an example of a generic function that turns each integer value
of an array into its negative counterpart. It takes a generic integer
parameter. The parameter is used inside the function's argument to
accept an array of signed integers:

```{code-cell} rust
fn negate<const N: usize>(mut a: [i16;N]) -> [i16;N] {
  for x in &mut a {
    *x = -*x;
  }
  a
}

println!("{:?}", negate([15, 9, 15000]));
println!("{:?}", negate([320, 4]));
```

:::{exercise} Bubble sort (★★★☆☆)
:label: gen-fct-sort
:enumerated: true

Write a generic function executes the
[Bubble sort](https://en.wikipedia.org/wiki/Bubble_sort) on any array.

- Implement the [Bubble sort](https://en.wikipedia.org/wiki/Bubble_sort)
  algorithm into a generic function.
- The function must accept a slice array of type `T`.
- Try to determine what trait boundaries we must require for `T`.
- Create an array of integers and sort it with the function.
- Create an enum type with multiple values.
- Try to guess which traits this custom type must implement.
- Create an array of this enum type and sort it with the function.
:::

[see solution](#gen-fct-sort-solution)
