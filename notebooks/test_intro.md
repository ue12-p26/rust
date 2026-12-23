# Introduction to Rust tests

Testing is an essential part of software engineering: it allows to
check that our code behaves as expected, to detect regressions when
we modify it, and to document the way our functions and modules
should be used.

Rust offering a testing framework built into the toolchain, the
`rustc` compiler and the `cargo` package manager provide everything
we need to write and run tests, without any external dependency.

### Two kinds of tests

Are distinguished natively by Rust:

- The *Unit Tests* that test the *internals* of our code.
- The *Integration Tests* that test the *public API* of our code.

## Unit tests

A *unit test* focuses on a small, isolated piece of code:

- A single function.
- A single method of a type (enum, struct, ...).
- Sometimes the chaining of methods from the same type.

Unit tests are written in the *same source file* as the code they
verify, inside a *specific module* that is only compiled when
testing. Because they live inside the source files, they have
*access to the private code* of the module (its functions, its
attributes, ...), which makes them ideal to check internal behaviour.

Being placed directly beside the code, unit tests help to check the
small building blocks of the application. They are typically:

- Numerous.
- Small.
- Fast to execute.

## Integration tests

An *integration test* verifies that the various parts of a project
work correctly *together*, as a whole. It treats the project the way
an external user of a library would.

Contrary to unit tests, integration tests are placed in a dedicated
`tests` folder, separated from the source code. Each test file is a
*separate crate* that only imports the *public* interface of our
project. Integration tests cannot access the internals of the
modules, since they act from outside.

Integration tests are generally fewer in number than unit tests, and
each of them exercises a complete use-case of the application. See
[Integration testing](#chp-integration-testing) to know more about
*integration tests*.
