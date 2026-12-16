# Introduction

A *method* is a function that is attached to a type (e.g.: `enum`,
`struct`) or a `trait`. To define *methods* for a type, we use the `impl`
keyword onto the name of our type and define the functions inside.

There exist two types of methods:

- *Static* methods: they do not reference an existing instance and are
  called using the type name (e.g.: `MyStruct::new()`). They are
  usually used to *construct* an object.
- *Instance* methods: they refer to an instance on which their code
  applies. They are called on an *instance* (e.g.: `my_obj.foo()`).

:::{note} What is an instance?
An *instance* is an *occurence* of a software element.

- It may be a *value*, like for example `-347i16`, which is an instance
  of the type `i16`.
- It may be an *object*, like for example `MyStruct::new()`, which
  creates a new object of type `MyStruct`.
- It may be *concrete* type made from a *generic* type, like for example
  `Vec<f32>` that is made from the `Vec<T>` generic type.
:::
