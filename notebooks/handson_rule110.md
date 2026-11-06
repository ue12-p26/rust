(handson-ruleonehundredandten)=
# Rule 110

The [Rule 110](https://en.wikipedia.org/wiki/Rule_110) cellular
automaton is a one-dimensional binary cellular automaton that is
known for its ability to support universal computation. It was
introduced by Stephen Wolfram in the early 1980s as part of his work
on cellular automata and complexity theory.

In [Rule 110](https://en.wikipedia.org/wiki/Rule_110), each cell in a
one-dimensional array can be in one of two states: 0 (off) or 1 (on).
The state of each cell in the next generation is determined by the
current state of the cell and its two immediate neighbors, according
to a set of rules. The rules for Rule 110 are as shown in
{numref}`tab-rule110`.

:::{list-table} Rule 110
:name: tab-rule110
:header-rows: 1
:align: center

* - Current Pattern
  - 111
  - 110
  - 101
  - 100
  - 011
  - 010
  - 001
  - 000
* - New State
  - 0
  - 1
  - 1
  - 0
  - 1
  - 1
  - 1
  - 0
:::

Traditionally, Rule 110 is visualized using a grid where each row
represents a generation of cells, from top to bottom, and each cell
is represented by a colored square (black for 1 and white for 0).
The evolution of the cellular automaton can produce complex patterns,
including gliders and other structures that can interact in
interesting ways.

The initial pattern of cells can significantly influence the
evolution of the automaton. A common starting point is a single "on"
cell in the center of an otherwise "off" array (see result in
{numref}`fig-rule110`), but more complex initial patterns can lead to
a wide variety of behaviors.

:::{figure} media/rule110_sample_run.png
:name: fig-rule110
:alt: Rule 110 evolution from a single cell
:width: 30%

Rule 110 evolution from a single cell
:::

## Other rules

Other notable rules exist that apply a different set of
transformations to the cells, such as Rule 30 and Rule 90, each
producing its own unique patterns and behaviors.

For [Rule 30](https://en.wikipedia.org/wiki/Rule_30), the rules are
as follows:

:::{list-table} Rule 30
:name: tab-rule30
:header-rows: 1
:align: center

* - Current Pattern
  - 111
  - 110
  - 101
  - 100
  - 011
  - 010
  - 001
  - 000
* - New State
  - 0
  - 0
  - 0
  - 1
  - 1
  - 1
  - 1
  - 0
:::

For [Rule 90](https://en.wikipedia.org/wiki/Rule_90), the rules are
as follows:

:::{list-table} Rule 90
:name: tab-rule90
:header-rows: 1
:align: center

* - Current Pattern
  - 111
  - 110
  - 101
  - 100
  - 011
  - 010
  - 001
  - 000
* - New State
  - 0
  - 1
  - 0
  - 1
  - 1
  - 0
  - 1
  - 0
:::

For [Rule 184](https://en.wikipedia.org/wiki/Rule_184), the rules are
as follows:

:::{list-table} Rule 184
:name: tab-rule184
:header-rows: 1
:align: center

* - Current Pattern
  - 111
  - 110
  - 101
  - 100
  - 011
  - 010
  - 001
  - 000
* - New State
  - 1
  - 0
  - 1
  - 1
  - 1
  - 0
  - 0
  - 0
:::

## Command line arguments

The program must accept the following command line arguments:

- `-n <number_of_generations>`: Specifies the number of generations
  to simulate.
- `-i <initial_pattern>`: A string of 0s and 1s representing the
  initial state of the cells.
- `-r <rule_number>`: The rule number to use for the simulation
  (e.g., 110 for Rule 110).
- `-o <output_file>`: The name of the output file where the
  simulation results will be saved.

The output file will contain the state of the cellular automaton for
each generation, with each generation represented as a line of 0s
and 1s.

## Tip

From the rule number, we can derive the transformation rules, the
decimal number of the rule being the representation of the binary
number formed by all the states put together. For example, Rule 110
can be represented in binary as `01101110`, which corresponds to the
new states for the patterns `111`, `110`, `101`, `100`, `011`, `010`,
`001`, and `000` respectively.
We thus just need to look at the binary representation of the rule
number to get the transformation rules.
