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

# Getter methods

*Getter methods* are *instance* methods that give access to
interesting values of an instance. The idea is to let the fields
hidden, and only give access to *getter methods* that return the field
values. This allows for future changes like:

- The change of the field's type.
- The change of the field's name.
- The removing of the field, replacing it with a computed value.

A *getter method* may have any name. However the two following forms
are the most common, for a field named `size`:

- `get_size()`.
- `size()`: this form seem to have a strong preference in the Rust
  community.

The *boolean* fields are a exception, and we choose different method
names for them. Here are the most common forms for a boolean field
named `compression`:

- `is_compressed()`.
- `compression_enabled()`.
- `has_compression_enabled()`.
- `compression_on()`.
- `has_compression_on()`.
- `compression()`: may be found, but this form does not make it
  explicit that the value is boolean.

A *getter method* takes as first argument a *reference* on `self`:

- This an *instance* method, because we want to access the values of a
  particular instance.
- We want a reference, because we do not want to move the instance,
  but just look at it.

As an example, consider the following type:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Rect {
  x: f32,
  y: f32,
}
```

We can define the following *getter methods*:

```{code-cell} rust
:class: seq-cont badges border

impl Rect {

  fn x(&self) -> f32 {
    self.x
  }

  fn y(&self) -> f32 {
    self.y
  }
}
```

Let us create an instance:

```{code-cell} rust
:class: seq-cont badges border

let r = Rect { x: -5.4, y: 10.8 };
```

We can print the field values using the *getter methods*:

```{code-cell} rust
:class: seq-stop badges border

(r.x(), r.y())
```
