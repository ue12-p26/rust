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

# Env var exercises

## Generic function for getting env vars

:::{solution} gen-fct-env-var
:label: gen-fct-env-var-solution
:::

We import the `env` module that we will use to get access to
environment variables and the `FromStr` trait in order to parse the
string value:

```{code-cell} rust
use std::env;
use std::str::FromStr;
```

The function is generic, and its type parameter `T` must implement the
`FromStr` trait:

```{code-cell} rust
fn get_env_or_default<T: FromStr>(key: &str, default: T) -> T {
  if let Ok(s) = env::var(key) {
    if let Ok(val) = s.parse::<T>() {
      val
    } else {
      default
    }
  } else {
    default
  }
}
```

We try on a string value and on an integer value:

```{code-cell} rust
let host: String = get_env_or_default("HOST", "localhost".to_string());
let port: u16 = get_env_or_default("PORT", 8080);

println!("Server starting on {}:{}", host, port);
```
