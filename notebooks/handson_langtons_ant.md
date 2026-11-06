(handson-ant)=
# Langton's Ant

The [Langton's Ant](https://en.wikipedia.org/wiki/Langton's_ant) is a
[Cellular automaton](https://en.wikipedia.org/wiki/Cellular_automaton)
made of an ant that walks on a square grid while coloring each tile
according to the following process:

1. If the ant is on a white tile, it turns 90° on the right, otherwise
   it turns 90° on the left.
2. The ant inverts the coloring of a tile before leaving it. A white
   tile becomes a black one, and a black tile becomes a white one.
3. The ant move forward to an adjacent tile.

This process is repeated at each step. See the animation below for an
illustration.

:::{image} media/langtons_ant.anim.gif
:alt: Langton's Ant animation
:align: center
:width: 40%
:::

The initial conditions are:

- The ant is oriented toward the *top*.
- The current tile is *white*.

Other conditions:

- There is *no limit* of the square grid.
- The "world" is *white*, meaning that any new tile is always white.

## Command line arguments

The program must accept at least the following arguments on the
command line:

- The *number of steps* to run, with a default value of 10.
- The path to the *output file* in which to write the state of the
  final step.
- A *verbose* option that enable the display of log messages.
- A flag option that enables live output. By default the program
  does not print live output or open any UI window.

*Text output*

The program must be able to run *without* live output, only from
command line, and output the state of the automata at the end.

### Format of the output file

The text output of the state at step N must be:

1. *First line*: `Step N` where `N` is the step number (i.e.: number
   of iterations). Step `0` is the start position.
2. *Second line*: `Y,X,DIR` where `Y` is the line number where the
   ant stands, `X` the column number and `DIR` the ant's orientation
   (`UP`, `DOWN`, `LEFT`, `RIGHT`).
3. *Following lines*: the square grid drawn by the ant, a *space
   character* represents a white tile and an `X` character a black
   tile.

Example:

```text
Step 10
2,0,DOWN
XX 
 XX
 XX
```

### Reference outputs

Here are the expected text outputs for different steps:
Step 0 [langtons_ant_step_0.txt](media/langtons_ant_step_0.txt),
Step 5 [langtons_ant_step_5.txt](media/langtons_ant_step_5.txt),
Step 10 [langtons_ant_step_10.txt](media/langtons_ant_step_10.txt),
Step 20 [langtons_ant_step_20.txt](media/langtons_ant_step_20.txt),
Step 100 [langtons_ant_step_100.txt](media/langtons_ant_step_100.txt).

We will use them to check our program inside the tests.

## Live output

When *live output* mode is enabled, the application displays, in
real time, the ant and its world using a
[GUI](https://en.wikipedia.org/wiki/Graphical_user_interface) or a
[TUI](https://en.wikipedia.org/wiki/Text-based_user_interface).

- The step iteration number must be visible.
- The ant must be positioned on its tile, and it must show its
  *orientation*. In TUI mode, we may use the following characters to
  indicate the orientation:

```text
<>^v
```

- The ant must always be visible.
- The world may be partially represented, but every visible square
  must be exact.

## Adding more moves

The basic Langton's Ant we have coded works with two colors, white
and black, and thus uses only two moves: Right & Left. It is called
an *RL* Langton's Ant.
We may decide to use more than two colors and cycle through them,
thus using a number of moves equal to the number of colors. With more
than two colors, we may decide to use more than two moves, and add a
*U-turn* and a *No change* move (i.e.: moving forward).
At each step:

1. We look at the current square's color (or color's index).
2. The color has an index in a table.
3. The index corresponds to a move to execute.
4. We change the color of the current square to the next color in
   the indices order.
5. We execute the move.

Work:

- Add a command line option `-m` to define more complex moves.
  Default value is `RL`.
- Add Other possible moves: `U` for a *U-turn*, and `N` for *No
  change*.
- Check the output with some values like `RLR`, `LLRR`, `RLNULR`,
  etc.

Some interesting examples:

- Three colors (e.g.: white, blue, black): we may do the moves *RLR*.
- Four colors: *LLRR*.
- Nine colors: *LRRRRRLLR*.
- Twelve colors: *LLRRRLRLRLLR* or *RRLLLRLLLRRR*.

## Hexagonal tiles

Another extension is to change the tiles' shape, allowing more
diverse moves.
With an *hexagonal tile*, the ant has 6 different moves:

- No change: $N$.
- U-turn (180°): $U$.
- Turn 60° clockwise : $R_1$.
- Turn 120° clockwise : $R_2$.
- Turn 60° counter-clockwise : $L_1$.
- Turn 120° counter-clockwise : $L_2$.

Work:

- Add an option `--hex` to enable hexagonal mode.
- The `-m` option must now accept input like `L2NNL1L2L1`.

Some interesting examples:

- Six colors: $L_2NNL_1L_2L_1$.
- Seven colors: $L_1L_2NUL_2L_1R_2$.
- Seven colors: $R_1R_2NUR_2R_1L_2$.
