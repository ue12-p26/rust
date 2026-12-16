(chp-runtime-poly)=
# Runtime polymorphism

:::{warning} To review
:class: readiness-toreview

:::

*Runtime* polymorphism is a mechanism through which an object can be
viewed in different ways during execution. Objects may be stored as their
original type or as any view they provide. When required, we test if an
object provides a certain view, and we transform it into this view.

{numref}`fig-runtime-poly` shows a set of types representing animals that
we may use for instance in a game. The animals are `Crocodile`, `Lizard`,
`Crow`, `Dolphin`. We have link each animal to a group (`Reptile`, `Bird`,
`Mammal`). These groups are our *views*. At runtime we may transform each
of our animal into its group/view. The view `Animal` represents a
super-group for all animals. The view `CanSwim`, `CanWalk`, `CanFly`
represent the capabilities of our animals. Below we find a list of
functions that may be applied to our animals. For instance the
`get_feather_type(Bird)` may be called on any animal object that provides
the `Bird` view.

:::{warning} Real runtime polymorphism is not always needed
The required view for an object may be known at compile-time. For
instance if we have a `Crocodile` object, the compiler knows it has the
`CanSwim` and the `CanWalk` abilities, that it is a `Reptile` and also an
`Animal`. Hence, the object will be transformed into the required view
when needed, at compilation. For instance the `make_fly(CanFly)` function
may be called directly on a `Crow` object, the compiler will transform
the object automatically.
However, once objects are transformed into views, we cannot transform
them into other views at compile time. We need runtime polymorphism. For
instance if we store objects of types `Crocodile`, `Lizard`, `Crow`, etc
as `Animal` into a collection, we need runtime polymorphism to get their
`CanSwim`, `CanWalk` and `CanFly` views.
:::

:::{figure} media/runtime_poly.svg
:name: fig-runtime-poly
:alt: Runtime polymorphism
:width: 80%

Runtime polymorphism
:::
