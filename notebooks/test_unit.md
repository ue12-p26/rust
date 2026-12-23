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

# Unit tests

## The test module

Unit tests are placed inside the source files, in a module
conventionally named `tests`, annotated with the `cfg(test)`
attribute:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

// ... some code of the module

#[cfg(test)]
mod tests {
  // the unit tests
}
```

The `cfg(test)` attribute tells `cargo` to compile the annotated code
only when the named configuration (i.e.: `test`) is used. This means
this module is entirely ignored when the project is compiled or
built normally, and is only included when we run the tests.

## The test function

A test is simply a function annotated with the `#[test]` attribute.
When the test framework runs, every function carrying this attribute
is executed in its own thread. If the function finishes without
panicking, the test passes; if it panics, the test fails. In order to
facilitate the writing of tests, we use *assertion macros* (see
[Assertion macros](#chp-assert-macros)) that *panic* if a test fails.

The following function declared inside a module:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

pub fn add(left: u64, right: u64) -> u64 {
  left + right
}
```

Can be tested with the following code:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn add_works() {
    let result = add(2, 2);
    assert_eq!(result, 4);
  }
}
```

:::{important} Test rules
Here is a sum-up of all the important rules to respect when writing
unit tests:

- The module `mod tests` allows to regroup and *isolate* all our
  tests.
- The `#[cfg(test)]` macro declare that the `tests` sub-module
  contains test functions to run.
- The `use super::*;` allows the test functions to access all code
  (private and public) defined inside the current module file.
- The `#[test]` macro declares a function as being a *test function*.
- Inside the test functions, we use *assertion* macros to panic when
  a test fails.
:::

(chp-assert-macros)=

## Assertion macros

To check the behaviour of our code, we use assertion macros. They
panic when their condition is not satisfied, and therefore make the
test fail.

- `assert!(expr)`: Panics if the expression `expr` evaluates to
  `false`.
- `assert!(expr, "msg")`: Same, but adds a custom failure message.
- `assert_eq!(a, b)`: Panics if `a` and `b` are not equal.
- `assert_ne!(a, b)`: Panics if `a` and `b` are equal.

The `eq` and `ne` variants require the compared values to implement
the `PartialEq` trait and a debug representation (`Debug`) for the
panic message.

## Testing private code

Because the `tests` module is declared inside a source file, it is a
*child* of the enclosing module. Thanks to the `use super::*`
statement, it can access the private items (functions, types,
attributes, ...) of that module, including those that are not
declared *public*.

Unit tests therefore allow to verify the *internal* behaviour of a
module.

## Testing a panic

Sometimes we expect a function to panic (e.g.: when it receives an
invalid argument). In that case, we can annotate the test with the
`#[should_panic]` attribute. The test then passes if the function
panics, and fails if it does not:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[test]
#[should_panic]
fn foo_panics_on_invalid_input() {
  foo(invalid_input); // this function panics
}
```

We can also check the content of the panic message. Any text between
parentheses of the `should_panic` attribute is searched (as a
substring) in the panic message:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[test]
#[should_panic(expected = "index out of bounds")]
fn index_out_of_bounds() {
  foo(invalid_input); // this function panics with a matching message
}
```

## Testing a Result

A test function may also return a `Result`. In that case it passes if
it returns `Ok(())`, and fails if it returns an `Err`. This allows to
use the
[Question Mark Operator](https://doc.rust-lang.org/stable/book/ch09-02-recoverable-errors-with-result.html#the--operator-shortcut)
in the test body:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

#[test]
fn test_that_returns_a_result() -> Result<(), String> {
  let result = foo(...);

  if result == ... {
    Ok(())
  } else {
    Err(String::from("some message."))
  }
}
```

A test returning a `Result` cannot use the `#[should_panic]`
attribute, or the assertion macros since they panic on failure.
