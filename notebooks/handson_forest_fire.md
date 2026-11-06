(handson-forestfire)=
# Forest-fire Model

The [Forest-fire Model](https://en.wikipedia.org/wiki/Forest-fire_model)
is *not* a realistic model of a forest fire, but a pure mathematical
model, which may exhibits a
[Self-organized Criticality](https://en.wikipedia.org/wiki/Self-organized_criticality)
behaviour under certain conditions. The model can studied in $n$
dimensions, but we will restrict ourselves to dimension $2$.

Given a grid $N \times N$ (empty or already filled with trees), we
apply the following rules on each step:

1. A burning cell turns into an empty cell.
2. A tree will burn if at least one neighbour is burning.
3. A tree ignites with probability $f$ even if no neighbour is
   burning.
4. An empty space fills with a tree with probability $p$.

The *neighbours* of a cell are the 4 cells at the top, left, right and
bottom of the cell.

:::{figure} media/forest_fire_model.png
:name: fig-forest-fire-model
:alt: Example of a Forest Fire Model simulation
:width: 30%

Example of a Forest Fire Model simulation
:::

## Objective

Design and implement a program that simulates the
[Forest-fire Model](https://en.wikipedia.org/wiki/Forest-fire_model).

The program must:

1. Generate a random starting grid or take a input file as a
   starting grid.
2. Save the starting grid in a file if randomly generated.
3. Simulate for $n$ steps.
4. Save the resulting grid in another file.

The grid file format is a text file with on each line the empty
spaces, trees and ignited trees represented by characters. For
instance:

- Space for an empty space.
- `o` for a tree.
- `*` for an ignited tree.

## Command line arguments

The program must accept *at least* the following command line
arguments:

- `-t/--nbtrees <INTEGER>`: The number of random trees to randomly
  generate at start. Default value is `0` and means that the
  starting file is read from disk as input. If value is set to a
  number greater than `0`, then this number of random trees is
  generated and the starting file is overwritten.
- `-s/--start-grid <FILENAME>`: The starting file from which to read
  starting forest, or to which write the random starting grid.
  Default value: `start_grid.txt`.
- `-o/--output <FILENAME>`: The file in which to write the final
  grid. Default value: `final_grid.txt`.
- `-f/--fire-probability <FLOAT>`: A value between `0.0` and `1.0`
  representing the probability a tree has to ignite alone.
- `-p/--tree-probability <FLOAT>`: A value between `0.0` and `1.0`
  representing the probability a empty space has to be filled with a
  tree.
- `-n/--nb-steps <INTEGER>`: The number of steps to run. This value
  must be set to a value greater than `0`.

## Live output

Implement a *live output* mode that displays the each step of the
running [Forest-fire Model](https://en.wikipedia.org/wiki/Forest-fire_model).
Use either a [GUI](https://en.wikipedia.org/wiki/Graphical_user_interface)
or a [TUI](https://en.wikipedia.org/wiki/Text-based_user_interface).

Additional command line argument:

- `-d`: Enable display.

When the dispay option is set, the program must simulate the forest
fire and display it in console or in a window:

- The step number must be printed.
- Trees are printed in *green* in GUI mode or with a `o` character in
  TUI mode.
- Ignited trees are printed in *red* in GUI mode or with a `*`
  character in TUI mode.
- Empty space are printed in *black* in GUI mode or with a *space*
  character in TUI mode.
