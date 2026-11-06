(handson-expectations)=
# Expectations

This chapter lists the global expectations for all hands-on sessions.
It covers project management, tests, design, logging, etc.

:::{important} Additional requirements
Attention! Some hands-on sessions may list additional requirements.
Make sure to also read carefully the hands-on session's page.
:::

## Project management

- The project must be created using Cargo.
- Dependencies must be added into the
  [Cargo.toml](https://doc.rust-lang.org/cargo/reference/manifest.html)
  using `cargo add` and put inside the right group (default or `dev`).
- The main binary must runnable with `cargo run`. If several binaries
  are defined, they must be runnable with `cargo run --bin <my_binary>`.
- Tests must be runnable with `cargo test`.
- Linting (`cargo clippy -- -W clippy::pedantic`) must return no error
  and no warning.

## Code design

- Model the objects of the application into custom types (structures
  or enums).
- Custom types must be as independent as possible, in order to keep a
  simple architecture and ease testing.
- Define methods in custom types for all code that act on the objects
  (returning value, computing, modification).
- All internal values must be hidden in custom types. Use methods to
  get and/or set values.
- Use design patterns ([Observer](https://en.wikipedia.org/wiki/Observer_pattern),
  [Factory](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)),
  ...) where they are appropriate.

## Tests

- Write unit tests for each module and sub-module.
- Write integration tests in `tests` folder to test interactions
  between the various modules.
- Tests must pass without error.

## Git usage

- Git must be used to version the project.
- The repository must be created either on GitHub or GitLab and
  shared with the teacher.
- The issue/branch/merge cycle must be used and respected.
- The final version of the project will have to reside inside the
  `main` branch.

## Prohibitions

- Global variables are forbidden (global constants are accepted).
- Some packages, that would solve the development too easily, may be
  forbidden in some hands-on. By default external crates (i.e.: other
  than the standard library) are forbidden, at the exception of those
  presented in the course (e.g.:
  [num_traits](https://crates.io/crates/num-traits),
  [clap](https://docs.rs/clap/latest/clap/),
  [env_logger](https://docs.rs/env_logger/latest/env_logger/),
  [regex](https://docs.rs/regex/latest/regex/)). In doubt, ask the
  professor.

## Code writing

- Respect the naming conventions for Rust. See
  [Naming conventions](#chp-naming-conventions)
- Names of enums, structs, functions, variables, etc must be chosen
  carefully.
- Useful comments must be written to explain the blocks of code
  inside functions.
- Documentation comments (see [Documenting items](#chp-doc-comments))
  must be used to explain the purpose of functions, enums, structs,
  ...
- Functions must have a reasonable size, otherwise they must be cut
  in smaller functions.

## Command line arguments

- The program must be runnable from command line.
- It must accept command line arguments that control its behaviour.
- The following arguments are compulsory:
  - `-h/--help`: Prints the help page that explains the program's
    purpose and lists all accepted command line arguments.
  - `-v`: Enable verbose mode level 1 (`-v -v` or `-vv` for level 2,
    etc). The verbose levels enable the printing of log messages of
    the corresponding levels.

## Logging

- The program must use the
  [env_logger](https://docs.rs/env_logger/latest/env_logger/) package,
  that uses the [log](https://docs.rs/log/latest/log/) package behind,
  to display logging messages of various levels (error, warning,
  info, debug).
- Enabling of the logging messages is done through the command line
  argument `-v`.
