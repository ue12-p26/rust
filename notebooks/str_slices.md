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

(chp-str-slices)=
# String slices

The `str` type is the basic type for storing strings. It is, for
instance, used when declaring hard-coded static strings (e.g.: `let s =
"abc";`). The characters are stored as a sequence of *bytes*.

The `str` type:

- Is a `[u8]` array.
- Is thus an *unsized* type like any array `[T]`.
- Integrates a UTF-8 validation layer. Thus any non-UTF-8 sequence will
  trigger a panic.
- Is not usable *as such*. Instead we use it as a slice `&str`.

The `str` type is thus only usable as a *slice*. Like other slices:

- `&str` is a *fat pointer*.
- It stores the start of the string and the length (i.e.: the number of
  bytes).
- The length is only known at *runtime*.

## `str` methods

In addition to methods provided by the generic slice (see
{numref}`tab-slice-methods`), the string slice `str` defines specific
ones and also improves some of the generic ones. See
{numref}`tab-str-methods` for a list of them and
[str](https://doc.rust-lang.org/std/primitive.str.html) for a full list.
Read well the documentation of methods returning a string, some methods
return a `&str` (when no modification is done), while others return a
`String` object (see [String](#chp-string)).

:::{list-table} Some methods of str
:name: tab-str-methods
:header-rows: 1
:align: center

* - Method
  - Description
* - `bytes()`
  - Get an iterator on the bytes.
* - `chars()`
  - Get an iterator on the characters.
* - `find(pattern)`
  - Search forward for a pattern.
* - `from_utf8(bytes)`
  - Convert a slice of bytes into a string slice.
* - `replace(pattern, s)`
  - Replace all matches of the pattern with the string s.
* - `rfind(pattern)`
  - Search backward for a pattern.
* - `to_lowercase()`
  - Convert the string into lowercase.
* - `to_string()`
  - Convert to a `String` object.
* - `to_uppercase()`
  - Convert the string into uppercase.
* - `trim()`
  - Remove white spaces at both ends of the string.
:::

## The length of string

Being a *regular slice*, the `len()` method of `&str` returns the
number of `u8` elements in the slice, not the number of UTF-8
characters contained in the string.

To get the number of UTF-8 characters, we must use the `chars()` method
that returns an iterator on the characters and count them. This
operation has a 𝒪(n) complexity, since we must read through the whole
string while recomposing all the UTF-8 characters.

Example:

```{code-cell} rust
let s = "Салам";
(s.len(), s.chars().count())
```

## Passing strings to functions

The following function accepts only a reference to a `String` object,
which is very limitating:

```{code-cell} rust
fn foo(s: &String) {
  println!("s: {s}");
}

let my_string = String::from("ABC");
foo(&my_string);
```

The following function accepts a string slice, which allows us to use
either a `String` object or a slice on a string literal. The function
will not see the difference:

```{code-cell} rust
fn foo(s: &str) {
  println!("s: {s}");
}

let s1 = "ABC";
let s2 = String::from("DEF");
foo(&s1);
foo(&s2);
```

:::{note} Automatic conversion
In our example `&s2` is of type `&String`. Rust automatically converts it
into `&str` because `String` implements the
[Deref](https://doc.rust-lang.org/std/ops/trait.Deref.html) trait for
`str`.
:::
