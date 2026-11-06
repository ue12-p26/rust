(handson-maze)=
# Maze

This hands-on session is insipred by an idea from Sébastien
Boisgérault.

In this exercise we want to generate randomly a maze onto a grid,
detect separated zones inside the maze, and find the correct path
between a start and an arrival cells.

## Objective

We want to write the command line programs define in
{numref}`tab-maze-fcts`.

:::{list-table} The programs to implement for the maze
:name: tab-maze-fcts
:header-rows: 1
:align: center

* - Program name
  - Description
* - `maze-gen`
  - Generate a random maze of a given size.
* - `maze-solve`
  - Solve a given maze, finding a path from start to end.
* - `maze-detect`
  - Detect the various separate zones in a given maze.
* - `maze-draw`
  - Display graphically a given maze and its solution.
* - `maze-draw-zones`
  - Display graphically the various separate zones in a given maze.
:::

## maze-gen

The `maze-gen` program generates a random maze of a given size. The
maze is represented as a grid of cells, where each cell can be either
a wall or a path.

The program should take the following command line arguments:

- `-w/--width <INTEGER>`: The width of the maze (number of columns).
- `-h/--height <INTEGER>`: The height of the maze (number of rows).
- `-s/--seed <INTEGER>`: An optional seed for the random number
  generator to ensure reproducibility.
- `-e/--emptiness`: A float between 0 and 1 indicating the proportion
  of empty cells in the maze.
- `-o/--output`: The output file where the maze will be saved.

The maze must be saved in a text format.
A first solution is to represent walls with a character (e.g.: `#`),
paths (i.e.: empty spaces) by another (e.g.: spaces), and start and
arrival with other two characters (e.g.: `S` and `A`):

```text
#######A##
#        #
#  ####  #
#  #  #  #
#  ####  #
#        #
#S########
```

Another solution is to store the coordinates of either the empty
cells or the walls, depending on which are less numerous.
Example:

```text
EMPTY_CELLS
30x30
START:(0,0)
ARRIVAL:(12,20)
0:3,5,6,7,10,11,15,16,19,20,28,29
1:...
```

The first line indicates whether the following coordinates are for
empty cells or walls.
The second line indicates the size of the maze (width x height).
The following lines indicate the coordinates of the cells, one line
per row.
Each line starts with the row index followed by a colon and a
comma-separated list of column indices.

### Maze generation algorithm

#### Complete randomness

A simple way to generate a maze is to randomly assign each cell to be
either a wall or a path, based on the `emptiness` parameter.

This way, we only control the percentage of empty cells in the maze,
but we do not guarantee that there is a path from the start to the
end of the maze.

#### Recursive backtracking

There are many algorithms to generate mazes. A simple one is the
recursive backtracking algorithm (see
[Maze generation algorithm](https://en.wikipedia.org/wiki/Maze_generation_algorithm)).

1. Start with a grid full of walls.
2. Choose a random starting cell and mark it as a path.
3. While there are unvisited cells:
   - If the current cell has unvisited neighbors:
     1. Choose a random unvisited neighbor.
     2. Remove the wall between the current cell and the chosen
        neighbor.
     3. Mark the chosen neighbor as a path.
     4. Push the current cell onto a stack.
     5. Move to the chosen neighbor.
   - Else if the stack is not empty:
     - Pop a cell from the stack and make it the current cell.

## maze-solve

The `maze-solve` program solves a given maze, finding a path from
start to end.
The program should take the following command line arguments:

- `--input`: The input file containing the maze to be solved.
- `--output`: The output file where the solution will be saved.

To find a path from start to end, we can use a graph traversal
algorithm like
[Breadth-First Search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search)
or [Depth-First Search (DFS)](https://en.wikipedia.org/wiki/Depth-first_search).

### Output format

Write the solution as a list of coordinates representing the path
from start to end.
Example:

```text
(0,0)
(0,1)
(1,1)
(2,1)
...
(9,9)
```

Alternatively, we can output the maze with the solution path marked
using a special character (e.g.: `*`):

```text
##########
#*       #
#* ####  #
#* #  #  #
#* ####  #
#********#
##########
```

## maze-detect

The `maze-detect` program detects the various separate zones in a
given maze.
The program should take the following command line arguments:

- `--input`: The input file containing the maze to be analyzed.
- `--output`: The output file where the zones will be saved.

To detect separate zones, we can use a graph traversal algorithm like
[Breadth-First Search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search)
or [Depth-First Search (DFS)](https://en.wikipedia.org/wiki/Depth-first_search)
to explore the maze and identify connected components.

### Output format

Write the zones as a list of coordinates for each zone.
Example:

```text
ZONE 1
(0,0)
(0,1)
(1,1)
ZONE 2
(2,2)
(2,3)
(3,3)
...
ZONE N
(8,8)
(8,9)
(9,9)
```

Alternatively, we can output the maze with each zone marked using a
unique character (e.g.: `a`, `b`, `c`, ...):

```text
##########
#aa#bbb#c#
#aa#####c#
#aa#aa#cc#
#aaaa##cc#
##########
```

## maze-draw and maze-draw-zones

The `maze-draw` and `maze-draw-zones` programs display a given maze
and its solution or zones, respectively, using a
[TUI](https://en.wikipedia.org/wiki/Text-based_user_interface) or
[GUI](https://en.wikipedia.org/wiki/Graphical_user_interface).

The `maze-draw` program should take the following command line
arguments:

- `--input`: The input file containing the maze to be drawn.
- `--solution`: The file containing the solution to be drawn.
