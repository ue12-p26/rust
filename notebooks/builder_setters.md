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

# Builder setters

In Rust, it is no possible to define default values in methods and
functions. This implies that in a constructor method we cannot make
optional the setting of certain fields. To be able to set default values
to fields and still allow the user to easily set his/her own values
while building a new object, we need another mechanism called *Builder
Setters*. The convention in Rust is to name those methods using the
`with_` prefix. The idea is to chain one more `with_...()` methods after
the call to the constructor `new()`. Each *builder setter* method:

- Takes ownership of the instance (`mut self`).
- Modifies it.
- Returns it.

As an example, let us write a `struct` representing the weight of a a
car, with its empty weight and the current volume of petrol:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Car {
  weight: f32, /* Empty weight in kg */
  petrol_vol: f32, /* Volume of petrol inside the tank in L */
  oil_vol: f32, /* Oil volume in L */
}
```

The constructor accepts only the empty weight, the volumes of oil and
petrol being set to a default value of 0L:

```{code-cell} rust
:class: seq-cont badges border

impl Car {
  fn new(weight: f32) -> Self {
    Self {
      weight,
      petrol_vol: 0.0,
      oil_vol: 0.0,
    }
  }
}
```

We implement the *builder setters* for the volumes of petrol and oil:

```{code-cell} rust
:class: seq-cont badges border

impl Car {

  fn with_oil(mut self, vol: f32) -> Self {
    self.oil_vol = vol;
    self
  }

  fn with_petrol(mut self, vol: f32) -> Self {
    self.petrol_vol = vol;
    self
  }
}
```

We may now create an instance of `Car` and set its volumes of petrol and
oil in one expression:

```{code-cell} rust
:class: seq-stop badges border

let car = Car::new(800.0).with_petrol(60.0).with_oil(1.5);
(car.weight, car.petrol_vol, car.oil_vol)
```

:::{exercise} Terminal (★☆☆☆☆)
:label: terminal
:enumerated: true

Implement a `Term` structure that represents a computer terminal
emulator:

1. The `Term` structure must contain the fields `width` and `height`
   that contains the number of character lines and columns it must
   display.
2. It must also include the foreground color `fg` and background color
   `bg`, encoded as a standard 16 colors palette (0=black, 1=red,
   2=green, 3=yellow, 4=blue, 5=magenta, 6=cyan, 7=white, and 8-15 as
   their bright variants) and stored as a `u8`.
3. Implement a `new()` constructor that takes only the `width` and the
   `height` arguments, and sets `fg` and `bg` to default values (black
   on white).
4. Implement two *builder setter* methods `with_fg()` and `with_bg()`
   that sets `fg` and `bg` to other values.
5. Implement two *getter* methods to retrieve the width and the height.
6. Implement two *setter* methods to change the width and the height.
7. Create an instance of `Term`, using the *builder setters* to set the
   colors.
8. Use the *setter* methods to modify the width and the height.
9. Use the *getter* methods to print the width and the height.
:::

[see solution](#terminal-solution)
