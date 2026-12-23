---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: bash
  display_name: Bash
  language: bash
---

(chp-folder-module)=
# Folder module

In addition to *file modules*, a module may also be defined by a
*folder*. Such a *folder module* makes it possible to group several
files (and possibly sub-folders) into a single module, sharing the
same namespace.

```{code-cell} bash
:tags: [remove-cell]

source bash-setup.sh
```

## Entry point file

When the compiler reads the declaration `mod foo;`, it searches in
the same folder for the module `foo`, under one of these two *forms*:

- a *file* named `foo.rs` alongside a folder named *foo*.
- a *folder* named `foo` that contains a file `mod.rs`.

The `mod.rs` file or the `name.rs` file is the *entry point* of the
folder module: it is the file that contains the module's own items,
and it is from this file that we may declare the module's
*sub-modules* with the `mod` keyword. In that sense, a folder module
behaves exactly like a single `foo.rs` file, the only difference
being that its content may be split across several files.

## Example

Here is a *folder module* named *mygreetings* in which we have
created a `mod.rs` file as the *entry point*, and a `hello.rs` file
that contains code:

```{code-cell} bash
:tags: [remove-cell]

mkdir mygreetings
cat >mygreetings/mod.rs <<EOF
mod hello;

pub use hello::personalized_hello;
EOF
cat >mygreetings/hello.rs <<EOF
pub fn personalized_hello(name: &str) {
  println!("Hello {name}!");
}
EOF
```

```{code-cell} bash
:class: dark-background full-color-output seq-start badges border

eza -T mygreetings
```

The code file `hello.rs` contains a single *public* function:

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

bat mygreetings/hello.rs
```

The `mod.rs` file loads the module file `hello.rs` and re-export the
function `personalized_hello()` so it can be used from outside the
`greetings` module and is seen as a direct item of `greetings` (i.e.:
not as a sub-module item):

```{code-cell} bash
:class: dark-background full-color-output seq-stop badges border

bat mygreetings/mod.rs
```

1. The `mod` keyword loads the module file `hello.rs` into the
   current namespace.
2. The `use` keyword import the function `personalized_hello()` into
   the current namespace.
3. The `pub` keyword re-export (i.e.: publish) the function
   `personalized_hello()` as part of the `greetings` folder module.

Here is an example of usage of this *folder module* (the following
example is a pure Rust snippet, not executed under the bash kernel of
this page):

```rust
mod mygreetings;

fn main() {
  mygreetings::personalized_hello("John");
}
```

## Nested folder modules

A folder module may in turn contain other *folder* modules, simply by
declaring them from within `mod.rs`. The mechanism is exactly the
same at every *level*: each `name/` folder is paired with a
`name/mod.rs` entry point, and the path to an item grows accordingly.

:::{tip} crate & super
As an example, the `crate` and `super` keywords, presented in the
[Module path](#chp-module-path) chapter, behave identically inside a
folder module. In particular, `super::` still refers to the *parent*
of the current module, whatever the file it lives in.
:::
