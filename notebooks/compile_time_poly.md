(chp-compile-time-poly)=
# Compile-time polymorphism

In computer science,
[polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
is the mechanism through which the *same* language object (e.g.: function,
structure, class, method, operator, ...) can take different forms, either
at *compile-time* or at *runtime*.

*Compile-time* polymorphism, also called *parametric* polymorphism, is a
type of [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
that is used by the compiler to generate *multiple versions* (i.e.:
instances) of a *parameterized* language object.

*Parametric* objects are not concrete, they never appear as-is inside the
final executable program. They are more like skeletons of code from which
we may generate one or more versions, depending of what values we choose
for the parameters. The parameters are placeholders for other language
objects, typically types, structures or base values like integers or
booleans, that can either be *fixed* by the developer or *deduced* from
the context by the compiler.

As an example, in {numref}`fig-param-poly`, we define a parametric
function `add(T,T)` whose code is generic. When using it the compiler
generates the needed version. For instance if we use it on 32 bit
integers, the compiler will generate `add<Int32>()`. So among all the
possible versions of `add(T,T)` only the ones really used are generated.
The same exact code is generated multiple times by the compiler, but we
have only written one function, and we have only one to maintain.

:::{figure} media/param_poly.svg
:name: fig-param-poly
:alt: Parametric polymorphism
:width: 80%

Parametric polymorphism
:::
