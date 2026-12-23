(chp-copyable)=
# Copyable types

In order to be *copyable*, a type must:

- Implement the [Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html)
  trait (see [Traits chapter](#chp-traits) about traits).
- *NOT* require any form of *resource management*: heap memory, file
  handles, locks, etc.

All built-in types implement `Copy`:

- All integer types: `i8`, `i16`, `i32`, `i64`, `i128`, `isize`, `u8`,
  `u16`, `u32`, `u64`, `u128`, `usize`.
- All floating-point types: `f32`, `f64`.
- The boolean type: `bool`.
- The character type: `char`.

Base composite types *automatically* implement `Copy` if all their
elements implement `Copy`:

- A [tuple](https://doc.rust-lang.org/std/primitive.tuple.html)
  implements `Copy` if all its fields implement `Copy` (e.g.:
  `(i32, bool)`).
- An [array](https://doc.rust-lang.org/std/primitive.array.html)
  implements `Copy` if its element type implements `Copy` (e.g.:
  `[i32; 5]`).
