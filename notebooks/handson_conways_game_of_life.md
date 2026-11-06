(handson-life)=
# Conway's Game of Life

The [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway's_Game_of_Life)
is a [Cellular automaton](https://en.wikipedia.org/wiki/Cellular_automaton)
in which a user provide an initial state that will evolve
automatically.

## Principle

In the Game of Life each cell represents a living cell (black color)
or a dead cell or void (white color).

The cells are represented on a square grid. Each cell (in blue) has 8
neighbours (in red) as shown in {numref}`fig-game-of-life-neighbours`.

:::{figure} media/game_of_life_cell_with_neighbours.png
:name: fig-game-of-life-neighbours
:alt: Neighbours of a cell in the Game of Life
:width: 30%

Neighbours of a cell in the Game of Life
:::

At each step, we check each known cell and apply the first matching
case among:

1. A living cell surrounded by 0 or 1 living cell, *dies*.
2. A living cell surrounded by 2 or 3 living cells, *stays alive*.
3. A living cell surrounded by more than 3 living cells, *dies*.
4. A dead cell surrounded by exactly 3 neighbours, becomes a *living
   cell*.

## Initial patterns

Most initial patterns lead to a complete extension of all living
cells.

Some patterns, like the *Glider* pattern, lead to a moving form:

:::{image} media/game_of_life_glider.anim.gif
:alt: Glider pattern animation
:align: center
:width: 40%
:::

Some other patterns, like the *Gosper Glider Gun*, expand:

:::{image} media/game_of_life_gosper_glider_gun.anim.gif
:alt: Gosper Glider Gun pattern animation
:align: center
:width: 60%
:::

We need to encode the initial patterns into files that we can provide
as a command line argument to our program.
We will encode the grid pattern with each row on a different line in
the file, and use the character `0` for dead cells and the character
`1` for living cells.

Here is an example of encoding for the *Glider* pattern:

```text
010
001
111
```

For convenience, we provide here the files for the Blinker pattern
[game_of_life_blinker.txt](media/game_of_life_blinker.txt), the Block
pattern [game_of_life_block.txt](media/game_of_life_block.txt), the
Glider pattern
[game_of_life_glider.txt](media/game_of_life_glider.txt), and the
Gosper Glider Gun pattern
[game_of_life_gosper_glider_gun.txt](media/game_of_life_gosper_glider_gun.txt).

## Objectives

Write a program that simulates the
[Conway's Game of Life](https://en.wikipedia.org/wiki/Conway's_Game_of_Life),
taking an input file that contains the starting pattern, running $m$
steps and outputing the result.
It must take the followimg command line arguments:

- `-i <my_input_file.txt>` to set the path to the initial pattern
  file.
- `-o <my_output_file.txt>` to set the path to the output file, that
  will contain the final state of our simulation, in the same format
  as the input file.
- `-m <number>` to set the number of steps to run.

## Live output

Implement a *live output* mode that displays the current state of the
pattern at each step. Use either a
[GUI](https://en.wikipedia.org/wiki/Graphical_user_interface) or a
[TUI](https://en.wikipedia.org/wiki/Text-based_user_interface).

The *live output* must:

- Use a grid of square tiles.
- Display the simulation *step by step*.
- Print living cells in black and dead cells in white.
- Print the step number.
- Allow the user to move the window using key controls (arrows, AWSD
  or HJKL) in order to recenter the display when the pattern goes
  outside the window (like with *Glider* or *Gosper Glider Gun*).
- Allow automatic centering by hitting key C. This will automatically
  recenter the window on the current location of the pattern (useful
  for the *Glider*).

Command line arguments to implement:

- `-d` display flag. By default no display of the *live output* is
  done. When enabled, the *live output* is displayed.

## Tips

- Create a `Cell` type to represent each cell.
- Use explicit names for the position attributes in the `Cell` (e.g.:
  `row` and `col`. This will avoid the common error of swapping the
  coordinates by mistake.
- Define the following methods for the `Cell` type:
  - `get_neighbours()`: return the list of 8 neighbour cells.
  - A comparison method allowing to sort a list of cells by their
    position. Useful to sort the living cells before writing them
    into a file.
- Use a set container to store the living cells. This will make it
  easy and fast to check if a cell is alive or dead.
- Each step of the simulation can be done in two phases:
  1. Create a new empty set for the next generation of living cells.
  2. For each living cell in the current generation:
     - Count the living cells among its 8 neighbours.
     - Decide if the cell is alive or not, and should be put inside
       the new set.
- Use a distinct class for the display. Do not mix display and
  simulation code.
