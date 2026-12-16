(chp-envvarsaccess)=
# Accessing environment variables

:::{warning} To review
:class: readiness-toreview

:::

:::{danger} TODO
:class: readiness-todo

- `var()`, `var_os()`, `vars()`, `vars_os()`.
- `join_paths()`.
- `split_paths()`.
:::

:::{exercise} Getting an environment variable (★★★☆☆)
:label: gen-fct-env-var
:enumerated: true

Write a generic function that:

- Takes the name of an environment variable. See
  [Environment variables](#chp-envvars) about environment variables.
- Takes a default value.
- Tries to read the environment variable's value and convert it into a
  desired type.
- Returns the value if found, otherwise returns the default value.

Use this function to get the environment variables:

- `HOST` (default value `"localhost"`).
- `PORT` (default value `8080`).
:::

[see solution](#gen-fct-env-var-solution)
