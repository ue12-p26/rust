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

# Tagged union

The `enum` keyword can also define a *tagged union*, which can be viewed
as an *enhanced enumerated type*.
A *tagged union* defines *variants* instead of *values*.
Each *Variant* can have zero or more associated internal values.
There are two flavours of Variants:

- The *tuple* style variant, declared with parenthesis, that accepts
  one or more unnamed values. Example:

  ```{code-cell} rust
  :tags: [skip-execution]
  :class: disabled

  enum Colour {
    Grey(u8),
    Rgb(u8,u8,u8),
  }
  ```
- The *struct* style variant, declared with curly brackets, that
  accepts one or more named fields. Example:

  ```{code-cell} rust
  :tags: [skip-execution]
  :class: disabled

  enum Colour {
    Grey { intensity: u8 },
    Rgb { red: u8, green: u8, blue: u8 },
  }
  ```

The two flavours can be mixed inside the same enum:

```{code-cell} rust
:tags: [skip-execution]
:class: disabled

enum Colour {
  Grey(u8),
  Rgb { red: u8, green: u8, blue: u8 },
}
```

*Tagged unions* are useful in many cases, in particular for defining
various & heterogeneous error types for an application.
For instance the following code defines an error type and several error
variants with nothing in common:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

#[derive(Debug)]
enum MyError {
  ProcessingFailure(String),
  UnknownPath(std::path::PathBuf),
  WrongNumberOfElements(u32),
  WrongSize { width: u16, height: u16 },
}
```

```{code-cell} rust
:class: seq-cont badges border

let errors = [
  MyError::ProcessingFailure("Error met when processing file.".to_string()),
  MyError::UnknownPath(std::path::PathBuf::from("/some/wrong/path/to/a/file")),
  MyError::WrongNumberOfElements(1500),
  MyError::WrongSize { width: 0, height: 10 },
];
```

```{code-cell} rust
:tags: [remove-cell]
:class: seq-cont badges border

for e in &errors {
  let _ = match e {
    MyError::ProcessingFailure(m) => m.clone(),
    MyError::UnknownPath(p) => format!("{}", p.display()),
    MyError::WrongNumberOfElements(n) => format!("{n}"),
    MyError::WrongSize { width: w, height: h } => format!("{w}{h}"),
  };
}
```

```{code-cell} rust
:class: seq-stop badges border

for e in errors {
  println!("{e:?}");
}
```

:::{exercise} Automaton State (★★☆☆☆)
:label: automaton-state
:enumerated: true

1. Implement an `enum` type named `State` that represents the states
   of an automaton: `Start`, `Stage1`, `Stage2`, `Stage3`, `Stop`.
2. Write a function `next_state()` that takes a state and returns the
   next. The order of the state is their order of definition. The next
   state after `Stop` is `Start`.
3. Starting from state `Stop` call 10 times `next_state()` and print
   each state.
:::

[see solution](#automaton-state-solution)
