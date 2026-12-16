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

# Str type

The type of the literal strings is `str`. More precisely `&'static
str`. The following definition:

```{code-cell} rust
let s = "abcdef";
s
```

is the equivalent to this other definition:

```{code-cell} rust
let s: &'static str = "abcdef";
s
```

Explanation of the `&'static str` type:

- `&str` is a [slice](https://doc.rust-lang.org/std/primitive.str.html)
  (i.e.: a piece of an array). See [Slices](#chp-slices) about slices.
- `'static` is a [lifetime](https://doc.rust-lang.org/nomicon/lifetimes.html).
  It means that the literal string is alive during the whole time the
  program is running. See [Lifetimes](#chp-lifetimes) about lifetimes.
