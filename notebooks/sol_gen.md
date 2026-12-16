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

# Generic exercises

## Generic enum

:::{solution} gen-enum
:label: gen-enum-solution
:::

To accept a different type for grey, we use two parameters `G` and `C`:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
enum Color<C, G> {
  Grey(G),
  Rgb(C, C, C),
}
```

We can then test this enum on a grey level and an RGB color:

```{code-cell} rust
:class: seq-stop badges border

let c1 = Color::<u8, u16>::Grey(0xa0b4);
let c2 = Color::<u8, u16>::Rgb(0x60, 0x70, 0x80);
(c1, c2)
```

## Integer wrapper

:::{solution} int-wrapper
:label: int-wrapper-solution
:::

We use the `PrimInt` trait from the `num-traits` crate to restrict `T`
to primitive integer types. `PrimInt` does not provide an
`is_power_of_two()` method directly, so we implement it using
`count_ones()`, which is available on `PrimInt`: a strictly positive
integer is a power of two when it has exactly one bit set. This example
requires the external `num_traits` crate, which is not available in
this notebook's kernel, so it is shown but not executed:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

use num_traits::PrimInt;

struct MyInt<T: PrimInt> {
  value: T,
}

impl<T: PrimInt> MyInt<T> {

  fn new(value: T) -> Self {
    Self { value }
  }

  fn value(&self) -> T {
    self.value
  }

  fn doubled(&self) -> T {
    self.value + self.value
  }

  fn is_power_of_two(&self) -> bool {
    self.value.count_ones() == 1
  }
}

let a = MyInt::new(20);
let b = MyInt::new(32);
println!("{} {} {}", a.value(), a.doubled(), a.is_power_of_two());
println!("{} {} {}", b.value(), b.doubled(), b.is_power_of_two());
```

## Bubble sort

:::{solution} gen-fct-sort
:label: gen-fct-sort-solution
:::

The [Bubble sort](https://en.wikipedia.org/wiki/Bubble_sort) algorithm
may be implemented as following:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

fn bubble_sort<T: std::cmp::PartialOrd + Clone>(a: &mut[T]) {

  // Start from second element and loop up to the end
  let mut i = 1usize;
  while i < a.len() {

    // Move up the current element to its right place
    let mut j = i;
    while j > 0 && a[j] < a[j-1] {

      // Swap elements
      (a[j], a[j-1]) = (a[j-1].clone(), a[j].clone());

      j -= 1;
    }

    // Go to next element
    i += 1;
  }
}
```

:::{important} Trait bounds
The `T` type must be comparable (`PartialOrd`) and clonable (`Clone`).
:::

We can test on an integer array:

```{code-cell} rust
:class: seq-cont badges border

let mut a = [12, -3, 5, 20, 7, -13, 8, 1];
bubble_sort(&mut a[..]);
a
```

We may define the following enum type to test our sorting function.
The traits `PartialEq`, `PartialOrd` and `Clone` are required by our
function, the `Debug` trait is for printing:

```{code-cell} rust
:class: seq-cont badges border

#[derive(Debug, PartialEq, PartialOrd, Clone)]
enum Color {
  White,
  Black,
  Red,
  Blue,
  Green,
  Yellow,
  Magenta,
  Cyan,
}
```

We test our custom type with the following array:

```{code-cell} rust
:class: seq-stop badges border

let mut b = [Color::Cyan, Color::Red, Color::White, Color::Yellow,
  Color::Black, Color::Green, Color::Blue, Color::Magenta];
bubble_sort(&mut b[..]);
b
```
