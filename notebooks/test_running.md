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

# Running tests

```{code-cell} bash
:tags: [remove-cell]

source bash-setup.sh
```

Let us define a new Cargo project:

```{code-cell} bash
:class: dark-background full-color-output seq-start badges border

cargo init --bin foo
eza -T foo
cd foo
```

We modify the `main.rs` file to include some functions and their
tests:

```{code-cell} bash
:tags: [remove-cell]

cat >src/main.rs <<EOF
fn main() {}

fn add(a: i32, b: i32) -> i32 {
  a + b
}

fn is_neg(n: i32) -> bool {
  n < 0
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn test_add_positive_numbers() {
    assert_eq!(add(0, 0), 0);
    assert_eq!(add(0, 1), 1);
    assert_eq!(add(2, 3), 5);
  }

  #[test]
  fn test_add_negative_numbers() {
    assert_eq!(add(0, -1), -1);
    assert_eq!(add(-2, -3), -5);
  }

  #[test]
  fn test_add_opposites() {
    assert_eq!(add(-1, 1), 0);
    assert_eq!(add(-2, 2), 0);
  }

  #[test]
  fn test_is_neg() {
    println!("Testing is_neg() function...");
    assert!(!is_neg(0));
    assert!(is_neg(-1));
  }
}
EOF
```

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

bat src/main.rs
```

To run all tests of the project, we use the `test` sub-command. This
compiles the application and its tests, then runs every test
function. A sum-up is printed with easy identifications of successes
and failures:

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

cargo test
```

## Filtering tests by name

It is possible to only a subset of the tests by providing a text
string. Only the test functions whose name contains this string will
be run:

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

cargo test add_opposites
```

## Passing arguments to the test application

The binary that actually runs the tests is a separate application.
We can pass arguments to it after a double dash `--`, that separates
the `cargo test` sub-command arguments from the test application
ones.

Here is an excerpt of the help page of the test binary:

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

cargo test -- --help | head -n 20
```

### Changing the parallelization

By default, tests are run *concurrently* in multiple threads. To
disable this parallelism and run all tests sequentially, we set the
number of threads to one:

```{code-cell} bash
:class: dark-background full-color-output seq-cont badges border

cargo test -- --test-threads=1
```

### Showing the output

By default, the test application only shows the output of a test
that fails. To display the `stdout` output (e.g.: messages printed
with `println!`) also for passing tests, we use the `show-output`
option:

```{code-cell} bash
:class: dark-background full-color-output seq-stop badges border

cargo test -- --show-output
```

## Ignoring tests

We can skip a test by annotating its function with the `ignore`
attribute. Such a test is then not run by default:

```rust
#[cfg(test)]
mod tests {

  #[test]
  #[ignore]
  fn my_slow_test() {
    // code that takes a long time to run
  }
}
```

To run the ignored tests explicitly, we use the `ignored` option:

```{code-cell} bash
:tags: [skip-execution]
:class: dark-background full-color-output disabled

cargo test -- --ignored
```
