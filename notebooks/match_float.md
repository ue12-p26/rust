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

(chp-match-floats)=
# Matching floats

Float values can be used inside a `match` statement. One way to match
them is to use *float ranges*:

```{code-cell} rust
match 1.4 {
  0.0..0.9  => println!("First case"),
  0.9..1.8  => println!("Second case"),
     x      => println!("Unhandled value {x}"),
}
```

Another way is to use variables with `if` statements:

```{code-cell} rust
match 3.7 {
  x if x <= 0.0  => println!("First case: {x}"),
  x if x <= 0.9  => println!("Second case: {x}"),
  x if x <= 3.3 => println!("Third case: {x}"),
  x if x <= 7.6 => println!("Fourth case: {x}"),
     x      => println!("Unhandled value {x}"),
}
```

:::{exercise} Variable price (★★☆☆☆)
:label: variable-price
:enumerated: true

Write a function `new_price()` that takes two floating-point numbers (the
quantity of bought nuts in kg and the current price per kg) and returns
one floating-point number (the new price per kg).
Depending of the *quantity bought* $m$, the function returns a *new
price* per kg $y$ computed from the *initial price* $x$ as following:

$$
y = \begin{cases}
  1.2x  & \text{for } m < 1 \\
     x  & \text{for } 1 \le m < 2 \\
   .8x  & \text{for } 2 \le m < 4 \\
   .5x  & \text{for } m \ge 4 \\
\end{cases}
$$

Use a `match` expression to handle the different cases and compute the
new price.
Apply the function on the following values, stored as tuples inside an
array:
:::

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start seq-stop badges border

let mass_prices = [(0.3, 3.4), (1.2, 2.7), (2.0, 2.9), (4.0, 3.2)];
mass_prices
```

[see solution](#variable-price-solution)
