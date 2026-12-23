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

# Result exercises

## Option or Result?

:::{solution} option-or-result
:label: option-or-result-solution
:::

### Option: an element that is not present

The function `find()` returns an `Option<usize>`. The `None` variant
represents the *absence of value* (i.e.: the case where the character
is not found). The `Some(i)` variant represents the case where the
character was found at index `i`:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

fn find(s: &str, c: char) -> Option<usize> {
  for (i, ch) in s.chars().enumerate() {
    if ch == c {
      return Some(i);
    }
  }
  None
}
```

Here are the results for the characters `'c'` and `'z'` on string
`"abcde"`:

```{code-cell} rust
:class: seq-stop badges border

(find("abcde", 'c'), find("abcde", 'z'))
```

No match is not an error: it is just the absence of a result, hence
the use of `None`.

### Result: a processing failure

The function `divide()` returns a `Result`. The `Ok(v)` variant
represents the correct value of the division, while the `Err` variant
reports the *failure* of the operation (dividing by zero):

```{code-cell} rust
:class: seq-start badges border

fn divide(a: i32, b: i32) -> Result<i32, &'static str> {
  if b == 0 {
    Err("Cannot divide by zero.")
  } else {
    Ok(a / b)
  }
}
```

Here are the results for the couple of values `(10, 2)` and `(10, 0)`:

```{code-cell} rust
:class: seq-stop badges border

(divide(10, 2), divide(10, 0))
```

Dividing by zero is an error *during* the processing, hence the use of
`Err`.
