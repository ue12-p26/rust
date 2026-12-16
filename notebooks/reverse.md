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

(chp-reverse)=
# Reverse<T>

:::{danger} Draft
:class: readiness-draft

:::

:::{danger} TODO
:class: readiness-todo

Show the usage of `Reverse<T>`.
:::

```{code-cell} rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

// Sort in descending order
let mut scores = vec![30, 10, 20];
scores.sort_by_key(|&s| Reverse(s)); // [30, 20, 10]

// Turn BinaryHeap (a max-heap) into a min-heap
let mut heap = BinaryHeap::new();
heap.push(Reverse(5));
heap.push(Reverse(1));
if let Some(Reverse(smallest)) = heap.pop() {
    println!("{smallest}"); // 1
}
```
