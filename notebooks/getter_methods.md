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

:::{important} Visibility & privacy
In Rust, everything that is inside a file is visible by all objects
defined in the same file. That means that the fields of a structure
are all *public* for every code in the file.
However, outside the file everything is *private* (i.e.: hidden)
unless made *explicitly public* (using the `pub` keyword).
Thus the *getter* methods are essential for giving access *safely* to
internal values.
To known more about privacy and modules, see [Module keyword](#chp-mod-kwd).
:::

## Naming a getter method

A *getter method* may have any name. However the two following forms
are the most common, for a non-boolean field (here we take the
example of field named `size`):

- `get_size()`.
- `size()`: this form seem to have a *strong preference* in the Rust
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

## Writing a getter method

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

struct Point {
  x: f32,
  y: f32,
}
```

We can define the following *getter methods*:

```{code-cell} rust
:class: seq-cont badges border

impl Point {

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

let p = Point { x: -5.4, y: 10.8 };
```

We can print the field values using the *getter methods*:

```{code-cell} rust
:class: seq-stop badges border

(p.x(), p.y())
```

## Encapsulation

To illustrate the interest of *encapsulation*, let us suppose we have
the following structure where `x` and `y` represent the coordinates of
the top-left corner:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Rect {
  x: f32,
  y: f32,
  width: f32,
  height: f32,
}
```

We define the constructor method:

```{code-cell} rust
:class: seq-cont badges border

impl Rect {

  fn new(x: f32, y: f32, width: f32, height: f32) -> Self {
    Self { x, y, width, height }
  }
}
```

Now let us suppose also that we have define the following *getter*
methods:

```{code-cell} rust
:class: seq-cont badges border

impl Rect {

  fn x(&self) -> f32 {
    self.x
  }

  fn y(&self) -> f32 {
    self.y
  }

  fn width(&self) -> f32 {
    self.width
  }

  fn height(&self) -> f32 {
    self.height
  }
}
```

```{code-cell} rust
:class: seq-cont badges border

let r = Rect::new(-5.4, 10.8, 5.4, 10.7);
```

```{code-cell} rust
:class: seq-stop badges border

(r.x(), r.y(), r.width(), r.height())
```

Now imagine we have defined a `Point` structure:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

struct Point {
  x: f32,
  y: f32,
}

impl Point {

  fn new(x: f32, y: f32) -> Self{
    Self { x, y }
  }

  fn x(&self) -> f32 {
    self.x
  }

  fn y(&self) -> f32 {
    self.y
  }
}
```

And we want to use it inside our `Rect` structure.
Replacing the fields will not cause any issue, since we have left the
internal fields hidden and expose only two methods to access them.
After modifying the internal fields, we will only need to update the
methods.

Let us first modify the `struct` definition:

```{code-cell} rust
:class: seq-cont badges border

struct Rect {
  p: Point,
  width: f32,
  height: f32,
}
```

We update the constructor method as following:

```{code-cell} rust
:class: seq-cont badges border

impl Rect {

  fn new(x: f32, y: f32, width: f32, height: f32) -> Self {
    Self { p: Point::new(x, y), width, height }
  }
}
```

And then the *getter* methods:

```{code-cell} rust
:class: seq-cont badges border

impl Rect {

  fn x(&self) -> f32 {
    self.p.x()
  }

  fn y(&self) -> f32 {
    self.p.y()
  }

  fn width(&self) -> f32 {
    self.width
  }

  fn height(&self) -> f32 {
    self.height
  }
}
```

The code for the construction of an object `Rect` has not changed:

```{code-cell} rust
:class: seq-cont badges border

let r = Rect::new(-5.4, 10.8, 5.4, 10.7);
```

Neither have the changed the access to the internal values:

```{code-cell} rust
:class: seq-stop badges border

(r.x(), r.y(), r.width(), r.height())
```

:::{tip} Publish the essential
The encapsulation technique has allowed us to *modify* our code
*without impacting* any code that uses our
[API](https://en.wikipedia.org/wiki/API).
This technique only works if:
- Every data is made inaccessible (i.e.: private).
- We expose only the necessary methods (i.e.: as few methods as
  possible).

Indeed, publishing a lot of types and methods in an
[API](https://en.wikipedia.org/wiki/API), more than necessary, makes
internal modifications harder to achieve.
:::
