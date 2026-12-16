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

(chp-string)=
# String

:::{danger} In progress
:class: readiness-inprogress

:::

The [String](https://doc.rust-lang.org/std/string/struct.String.html) type
is a wrapper around `Vec<u8>` that handles UTF-8 strings allocated inside
the heap memory.

:::{note} UTF-8 encoding
UTF-8 is a common encoding scheme of Unicode characters on plain byte
(i.e.: 8 bits) values. In UTF-8, each Unicode character is encoded on
one or more bytes. Not all combinations of bytes give a legitimate
UTF-8 encoding.
`String` instances, like string literals and string slices (see
[String slices](#chp-str-slices) and [String](#chp-string)), store
sequences of plain bytes in a `Vec<u8>` vector, and add a layer of
UTF-8 checking, thus ensuring that a valid UTF-8 string is stored.
To know more about *character encoding*, see
[Character encoding](#chp-chr-enc).
:::

See {numref}`tab-string-methods` for a partial list of its methods and
[String](https://doc.rust-lang.org/std/string/struct.String.html) for the
full list.

:::{list-table} Some methods of String
:name: tab-string-methods
:header-rows: 1
:align: center

* - Method
  - Description
* - `as_bytes()`
  - Returns a byte slice.
* - `as_mut_str()`
  - Returns a mutable string slice.
* - `as_str()`
  - Returns a string slice.
* - `capacity()`
  - Returns the instance's capacity in bytes.
* - `clear()`
  - Removes all characters.
* - `drain(r)`
  - Removes a range of characters and returns an iterator on them.
* - `from(s)`
  - Creates a string from a literal string.
* - `insert(i, c)`
  - Inserts a character at the specified index.
* - `insert_str(i, s)`
  - Inserts a string slice at the specified index.
* - `into_bytes()`
  - Converts (and consumes) the `String` into a `Vec<u8>`.
* - `is_empty()`
  - Returns `true` if the instance contains no character.
* - `len()`
  - Returns the number of bytes of the string.
* - `new()`
  - Creates an empty string.
* - `pop()`
  - Removes and returns the last character.
* - `push(c)`
  - Appends one character to the string.
* - `push_str(s)`
  - Appends a string slice to the string.
* - `remove(i)`
  - Removes and returns the character at the specified index.
* - `replace_range(r, s)`
  - Replaces a range of characters by a string slice.
* - `reserve(n)`
  - Reserves additional memory space (i.e.: increases the capacity).
* - `shrink_to(n)`
  - Shrinks the capacity to specified size.
* - `shrink_to_fit()`
  - Shrinks the capacity in order to match length.
* - `truncate(n)`
  - Shortens the string to the specified length.
* - `with_capacity(n)`
  - Creates a new empty `String` with the specified capacity.
:::

## New empty string

The `new()` method builds a new *empty* string:

```{code-cell} rust
let s = String::new();
s
```

## New instance from literal string

Using the `from()` method, we can build a `String` instance from a *literal*
string:

```{code-cell} rust
let s = String::from("abc");
s
```

## Appending to a String object

The `push()` method appends a character to a string:

```{code-cell} rust
let mut s = String::new();
s.push('a'); // Append a single character
s
```

The `push_str()` method appends a *string slice* to a string:

```{code-cell} rust
let mut s = String::new();
s.push_str("def");
s
```

:::{note} String slice
A *literal string* is a type of *string slice*.
We will present *string slices* in a later chapter (see
[String slices](#chp-str-slices)). For now, we only need to see them as a
sort of sub-strings that are defined by a *start* and a *length*.
:::

(chp-format)=
## format!() macro

The [format!() macro](https://doc.rust-lang.org/std/macro.format.html) allows
to build a `String` instance using formatting codes from
[fmt](https://doc.rust-lang.org/std/fmt/index.html) module.

Plain literal strings are transformed into `String` objects:

```{code-cell} rust
let s = format!("My string");
s
```

However the real advantage of the `format!()` macro is the formatting
instructions inserted with curly brackets (`{}`).
In the following example we use the curly brackets notation to insert
the value of the variable `n`:

```{code-cell} rust
let n = 10;
let s = format!("Number: {n}");
s
```

:::{note} Format trait
As long as a type define the required *format trait* (see
[Traits chapter](#chp-traits)), we can use it inside a `format!()`
macro.
Examples of *format traits*: `Display`, `Debug`, `Binary`, ...
See [Traits chapter](#chp-traits) about traits, and
[Format traits](#chp-format-traits) for *format traits*.
:::

In the following example, we use `format!()` to concatenate two strings:

```{code-cell} rust
let s1 = String::from("abc");
let s2 = String::from("def");
let s3 = format!("{s1}{s2}");
s3
```

String alignment:

```{code-cell} rust
let s = "abc";
format!("#{s:<7}#{s:.<7}#{s:^7}#{s:>7}#")
```

Formatting a zero padded integer:

```{code-cell} rust
let n = 16;
format!("{n:05}")
```

Formatting a floating-point number:

```{code-cell} rust
let x = 1893.7834;
format!("{x} {x:.5} {x:.2} {x:.3e} {x:.2E}")
```

Formatting an integer into binary, octal or hexadecimal:

```{code-cell} rust
let n = 170;
format!("{n:b} {n:o} {n:x} {n:X} {n:04x}")
```

Formatting a complex object using the *Debug* formatter:

```{code-cell} rust
let t = (1.5, "abc", true);
format!("{t:?}")
```

:::{exercise} Vector of strings (★☆☆☆☆)
:label: vec-str
:enumerated: true

1. Define a string vector and fill it with the strings `abc`, `def` and
   `ghi`.
2. Loop on the elements of the vector and print each value on a line.
:::

[see solution](#vec-str-solution)

:::{exercise} Strings in struct (★★☆☆☆)
:label: str-struct
:enumerated: true

1. Define a `struct` named `Book` that contains the fields `title`,
   `author` and `year`, using the `String` type for strings.
2. Implement the `new()` constructor that takes as argument a `title`,
   an `author` and a `year`.
3. Implement the three access methods for the three fields.
4. Create an instance of `Book` and print the values of its three
   fields.
:::

[see solution](#str-struct-solution)

:::{exercise} Splitting a string (★★☆☆☆)
:label: str-split
:enumerated: true

Look into the `str` methods in order to split the following strings
into sub-strings:

1. Split the string `"a b c d e f"` using the space character as
   delimiter.
2. Split the string `"ab..cde..f..ghi..jk..l"` using the `".."`
   delimiter.
:::

[see solution](#str-split-solution)

:::{exercise} Iterating over a string (★★☆☆☆)
:label: str-iter
:enumerated: true

Iterate over the string `"Салам"` (*Salam*/*Hello* in Kyrgyz) with a
`for` loop and find the right `str` methods to call.

1. Iterate on the characters of the string, and print each character.
2. Iterate on the bytes of the string, and print each byte.
3. What do you observe?
:::

[see solution](#str-iter-solution)

:::{exercise} Searching into a string (★★☆☆☆)
:label: str-search
:enumerated: true

Find all lowercase character in the string `"AbCDeFGHijkL"` and print
them.
:::

[see solution](#str-search-solution)
