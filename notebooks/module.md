(chp-module)=
# Module

A [module](https://doc.rust-lang.org/reference/items/modules.html) is
a set of items (functions, types, `struct`s, `enum`s, `trait`s,
constants, etc.) grouped together in a single *namespace*. Modules
allow to organize the code of a project into logical blocks, to
*encapsulate* implementation details and to control the *visibility*
of the items they contain.

### A module can be

- Defined using the [mod](https://doc.rust-lang.org/std/keyword.mod.html)
  keyword.
- A file. Any code file (i.e.: `.rs` files) is a module.
- A folder.

## Visibility

By default, all the items defined inside a module are *private*:

- The module's items are only accessible from within the *module
  itself* and its *sub-modules*.
- An item that must be accessible from outside the module must be
  explicitly declared *public* by prefixing its definition with the
  [pub](https://doc.rust-lang.org/std/keyword.pub.html) keyword.
