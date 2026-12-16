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

# Memory exercises

Using what we have seen above, we are able to write a function that
computes a new value and returns it. We can use this function to
overwrite (i.e.: we use the variable shadowing feature, see
[Variable shadowing](#chp-var-shadow)) our variable with a new value:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

fn inc(n: i16) -> i16 {
  n + 1
}

let a = 5;
let a = inc(a);
a
```

What we have done in the previous example is:

- Pass a value to function `inc()`.
- Compute a new value inside the function.
- Define a new variable `a`, shadowing the previous `a` variable, and
  initialize it with the returned value of `inc()`.

It looks like we have modified `a`, while all we have done is
redefining a new variable of the same name. Both version of the
variable `a` are *immutable*.

Making the variable *mutable*, we can reset its value:

```{code-cell} rust
:class: seq-stop badges border

let mut b = 7;
b = inc(b);
b
```

## Two ways of accessing a value by index

:::{solution} indexing-vec
:label: indexing-vec-solution
:::

The `String` struct allocates memory on the *heap* and thus does not
implement the `Copy` trait. As a consequence, indexing the vector
(`v[0]`) results in a tentative to move the value.

The compiler suggests us two solutions:

- Either *borrow* the indexed value (`&v[0]`).
- Or *clone* it (`v[0].clone()`).

Here is the *borrowing* solution:

```{code-cell} rust
{
  let mut v: Vec<String> = Vec::new();
  v.push(String::from("abc"));
  let a = &v[0];
  println!("{a}");
}
```
