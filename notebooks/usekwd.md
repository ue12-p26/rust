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

(chp-use-kwd)=
# Use keyword

:::{danger} Draft
:class: readiness-draft

This section is still being written.
:::

The [use](https://doc.rust-lang.org/std/keyword.use.html) keyword
allows to load the namespace of a module or an item in order to
reference it directly instead of using the full namespace path.

This means, instead of writing:

```{code-cell} rust
:tags: [remove-cell]

:clear
```

```{code-cell} rust
:class: seq-start badges border

let p = std::path::Path::new("/some/text/file.txt");
```

We may write:

```{code-cell} rust
:class: seq-cont badges border

use std::path::Path;
```

```{code-cell} rust
:class: seq-stop badges border

let p = Path::new("/some/text/file.txt");
p
```

```{code-cell} rust
:class: seq-start badges border

use std::path::{Path, PathBuf};
```

```{code-cell} rust
:class: seq-stop badges border

let p1 = Path::new("/some/text/file.txt");
let mut p2 = PathBuf::from("/my/folder");
p2.push("another_file.txt");
(p1, p2)
```
