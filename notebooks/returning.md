# Returning a value

When a value is returned from a function, the same thing happens as
when a value is passed:

- Either it is *copied*.
- Or it is *moved*. However the moving is of *no consequence*, since
  we *leave* the function and thus *no code will be executed* after
  that inside the function.

In both cases:

- The caller of the function gets the *ownership* of the returned
  object.
- A *copy* of the stack memory is made (though optimizations may
  squeeze that).

:::{danger} TODO
:class: readiness-todo

Add exercise.
:::
