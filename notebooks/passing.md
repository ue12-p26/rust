# Passing a value

When a value is passed from a variable to another variable or into a
function's call, one of two things happen to the *ownership* of the
variable:

- Either it is *copied*.
- Or it is *moved*.

The *choice* between the two possibilities is *automatic*. It is done
by the compiler by looking at the *type* of the value. If the *type*
is marked as *copyable*, the value is duplicated and both values are
independent. Otherwise, the value is *copied* but the original value
is marked as *invalid*, the ownership has moved to the copy's scope.
See {numref}`tab-ownership-passing`.

:::{list-table} What happens to ownership when passing a value
:name: tab-ownership-passing
:header-rows: 1
:align: center

* - Type is copiable
  - Compile-time
  - Original variable
  - Runtime
* - Yes
  - Copy of ownership
  - Still usable
  - The object is bitwise copied
* - No
  - Ownership is moved
  - No more usable
  - The object is bitwise copied
:::
