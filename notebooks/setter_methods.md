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

# Setter methods

Once an object has been built, we may modify its data through *setter
methods*. Those methods take a *mutable reference* to the `self`
instance, and thus can modify the values of the fields. We usually name
the *setter methods* using the `set_` prefix.

As an example, let us write a `struct` representing a car, with its empty
weight and the current volume of petrol:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Car {
  weight: f32, /* Empty weight in kg */
  petrol_vol: f32, /* Volume of petrol inside the tank in L */
}
```

The constructor accepts only the empty weight, the volume of petrol
being set to a default value of 0L:

```{code-cell} rust
:class: seq-cont badges border

impl Car {
  fn new(weight: f32) -> Self {
    Self {
      weight,
      petrol_vol: 0.0,
    }
  }
}
```

To set the volume of petrol, we define a *setter method*:

```{code-cell} rust
:class: seq-cont badges border

impl Car {
  fn set_petrol(&mut self, vol: f32) {
    self.petrol_vol = vol;
  }
}
```

Let us create an instance of `Car`:

```{code-cell} rust
:class: seq-cont badges border

let mut car = Car::new(800.0);
```

To modify the petrol volume in this instance we use the *setter method*:

```{code-cell} rust
:class: seq-stop badges border

car.set_petrol(40.0);
(car.weight, car.petrol_vol)
```
