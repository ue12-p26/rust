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

(chp-custom-rand)=
# Custom randomize

Rust does not provide a random number generator in its standard library.
We show here how to implement a simple generator, using the clock.

We define a *tuple struct* (see [Tuple struct](#chp-tuple-struct)) that simply
contains an unsigned integer:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct RandGen(u64);
```

The default constructor takes an unsigned integer, the *seed*, to
initialize the generator:

```{code-cell} rust
:class: seq-cont badges border

impl RandGen {
  fn new(seed: u64) -> Self {
    // Make sure the seed is never zero
    Self(seed | 1)
  }
}
```

We define another constructor that initializes a generator using the clock.
The function takes the lower part of the time expressed in nanoseconds.
It make sures the result is never zero, but $1$ in the worst case.

```{code-cell} rust
:class: seq-cont badges border

use std::time::{SystemTime, UNIX_EPOCH};

impl RandGen {
  fn from_clock() -> Self {

    // Get the lower part of the time
    let t = SystemTime::now()
      .duration_since(UNIX_EPOCH)
      .unwrap()
      .as_nanos() as u64;

    // Make sure the number is never zero
    Self(t | 1)
  }
}
```

The `next()` method is a generator logic, where new numbers are created.
We use bitwise operator, since they are fast to modify an integer number.
Calling several operators, even if always in the same order, will create a
feeling of randomness:

```{code-cell} rust
:class: seq-cont badges border

impl RandGen {
  fn next(&mut self) -> u64 {
    let mut n = self.0;
    n ^= n << 13;
    n ^= n >> 7;
    n ^= n << 17;
    self.0 = n;
    n
  }
}
```

The follow `range()` uses `next()` to generate an integer between two
bounds, both included:

```{code-cell} rust
:class: seq-cont badges border

impl RandGen {
  fn range(&mut self, lo: i32, hi: i32) -> i32 {
    lo + (self.next() % (hi - lo + 1) as u64) as i32
  }
}
```

Here is an example of 10 random numbers generated using a fixed seed:

```{code-cell} rust
:class: seq-cont badges border

let mut rg = RandGen::new(0);
for _ in 0..10 {
  print!("{} ", rg.range(1, 21));
}
```

Here is another example of 10 random numbers, this time generated using the
clock as seed:

```{code-cell} rust
:class: seq-stop badges border

let mut rg = RandGen::from_clock();
for _ in 0..10 {
  print!("{} ", rg.range(1, 21));
}
```
