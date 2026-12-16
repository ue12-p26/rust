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

# Regular struct

In Rust, a structure is defined using the `struct` keyword, as in the
following example that defines a `Rect` data type:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Rect {
  x: i64,
  y: i64,
  width: usize,
  height: usize,
}
```

We initialize an instance of a `struct` by setting a *value* for each
field:

```{code-cell} rust
:class: seq-cont badges border

let r1 = Rect {
  x: 10,
  y: -5,
  width: 75,
  height: 30,
};
```

To retrieve a field's value, we simply name the field we want to access
on the instance:

```{code-cell} rust
:class: seq-cont badges border

(r1.x, r1.y, r1.width, r1.height)
```

:::{tip} Field Init Shorthand
The *Field Init Shorthand* uses the name of variables to initialize a
struct instance.
:::

If we define the three following variables:

```{code-cell} rust
:class: seq-cont badges border

let x: i64 = 2;
let y: i64 = 18;
let width: usize = 200;
let height: usize = 300;
```

We can use them to create a `Rect` instance. The names of the variables,
because they match the names of the fields, will be used by the compiler
to know how to initialize the `Rect` instance:

```{code-cell} rust
:class: seq-cont badges border

let r2 = Rect {
  x,
  y,
  width,
  height,
};
```

Here is the instance's content:

```{code-cell} rust
:class: seq-cont badges border

(r2.x, r2.y, r2.width, r2.height)
```

:::{tip} Struct Update Syntax
The *Struct Update Syntax* allows to create a new object from an
existing object. In the following code, we use the fields from `r1`
to complete the missing fields in `r3`:
:::

```{code-cell} rust
:class: seq-cont badges border

let r3 = Rect {
  width: 380,
  ..r1
};
```

Here is the result:

```{code-cell} rust
:class: seq-stop badges border

(r3.x, r3.y, r3.width, r3.height)
```

For constructing an object, we do not usually use directly the curly
braces syntax, but define a *constructor method*, named `new()` by
convention. We will see the `new()` method in the next chapter.
