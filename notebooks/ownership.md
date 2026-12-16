# Ownership

In Rust, the first basic principle of memory is *ownership* in which a
value belongs to its variable. This is a *compile-time* concept. When
we pass a value, the *ownership* of this value is passed to the
recipient. This means that:

- The current scope *loses* the ownership.
- The compiler marks the variable containing the value as *invalid*.
- Any use of this variable *after* the lost of the ownership will result
  in a compiler *error*.
- The recipient gets the *full ownership* of the value.

Passing an ownership happens when:

- A value is *passed* into another variable, inside the same scope or a
  sub-scope.
- A value is *passed* to a function as an argument.
- A value is *returned* from a function or an expression.
