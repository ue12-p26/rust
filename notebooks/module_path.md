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

(chp-module-path)=
# Module path

```{code-cell} bash
:tags: [remove-cell]

source bash-setup.sh
```

## For an external crate

The module path for an external crate starts with the crate's name.
As an example, for the crate [ratatui](https://docs.rs/ratatui/latest/ratatui/),
we would write the following line to import the `Frame` type (the
following examples are pure Rust snippets, not executed under the
bash kernel of this page):

```rust
use ratatui::Frame;
```

If an item that we want to import is suited inside a sub-folder, we
must write the full path to the item. Example:

```rust
use ratatui::crossterm::terminal::disable_raw_mode;
```

If we want to import multiple objects, we use curly braces and
separate the items with commas:

```rust
use ratatui::crossterm::terminal::{
  disable_raw_mode, enable_raw_mode,
  EnterAlternateScreen, LeaveAlternateScreen,
};
```

Be careful with crates that contain an hyphen (`-`) in their name.
The hyphen is replaced by an underscore (`_`) for their module name.
As an example, for the crate `nom-exif`, we need to write `nom_exif`
while inside our code:

```rust
use nom_exif::EXif;
```

## Inside a project

A Rust project defines by default a *single crate* that contains at
least one target (either a library or a binary). Each target is
defined by a *starting file*:

- `main.rs` for the default binary target.
- `lib.rs` for the default library target.
- Any other Rust code file defined inside the `Cargo.toml` file.

This *starting file* represents the *top* module. From this file, we
load every other module using the
[mod](https://doc.rust-lang.org/std/keyword.mod.html) keyword.

For instance, here is the content of a module file named
`mygreetings.rs`:

```{code-cell} bash
:tags: [remove-cell]

cat >mygreetings.rs <<EOF
pub fn hello() {
  println!("Hello!");
}
EOF
```

```{code-cell} bash
:class: dark-background full-color-output seq-start seq-stop badges border

bat mygreetings.rs
```

To load this module file inside the `main.rs` file, that is located
inside the same folder (i.e.: the `src` folder), we use the `mod`
keyword (the following examples are pure Rust snippets, not executed
under the bash kernel of this page):

```rust
mod mygreetings;
```

The `hello()` function can now be called by using the module
*namespace* (i.e.: `mygreetings::`):

```rust
fn main() {
  mygreetings::hello();
}
```

With the [use](https://doc.rust-lang.org/std/keyword.use.html)
keyword, we can import the `hello()` function directly inside the
current file's namespace, and avoid typing `mygreetings::`:

```rust
mod mygreetings;
use mygreetings::hello;
```

The function `hello()` is now part of the current file's *namespace*:

```rust
fn main() {
  hello();
}
```

### Super namespace

The [super](https://doc.rust-lang.org/std/keyword.super.html) keyword
is used inside a module path to indicate the *parent* module of the
current module.

As an example, take the following function defined inside the
current module:

```rust
fn hello_from_super() {
  println!("Hello from super!");
}
```

We now create a sub-module, with inside a function that calls the
parent module's function. Without the `super` keyword, the compiler
would not search for the function inside the parent module:

```rust
mod greetings {

  pub fn hello_from_sub() {
    println!("Hello from sub!");
    super::hello_from_super();
  }
}
```

Here the result:

```rust
fn main() {
  greetings::hello_from_sub();
}
```

### Crate level

The [crate](https://doc.rust-lang.org/std/keyword.crate.html)
keyword, works in the same way as the `super` keyword, but refers
always to the *top* module.

As an example, take the following function defined inside the current
module:

```rust
fn hello_from_top() {
  println!("Hello from top!");
}
```

We then create two *nested* sub-modules, with a function inside the
inner module. One way to call `hello_from_top()` from there would be
to use `super::super::`, but `crate::` is shorter:

```rust
mod foo {

  pub mod greetings {

    pub fn hello_from_sub_sub() {
      println!("Hello from sub-sub!");
      crate::hello_from_top();
    }
  }
}
```

Here is the result:

```rust
fn main() {
  foo::greetings::hello_from_sub_sub();
}
```
