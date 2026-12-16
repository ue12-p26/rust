# Encapsulation

When creating custom types (like `struct` or `enum`) that contain
*internal data*, we want to control the access to this internal data
in order to:

- Avoid harmful alteration of the data.
- Act on changes to the data (e.g.: value checking).
- Allow future changes of the internal representation.

The mechanism that allows to control access is called
[encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)),
and relies on:

1. The *hiding* of the internal representation.
2. The publication of *getter* methods to access values.
3. The publication of *setter* methods to allow modification of
   values.
