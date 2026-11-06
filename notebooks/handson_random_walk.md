(handson-randomwalk)=
# Random Walk

:::{danger} TODO
:class: readiness-todo

Present [Random walk](https://en.wikipedia.org/wiki/Random_walk),
[Wiener process](https://en.wikipedia.org/wiki/Wiener_process) and
[Brownian motion](https://en.wikipedia.org/wiki/Brownian_motion).
:::

## Objective

- Simulate 2D random walks.
- Use a GUI to render the random walks.
- Simulate multiple particles at the same time.
- Use a different color for each particle.
- Print the full path of each particle.

## Command line arguments

- `-o/--output <PATH>`: The file in which to write the final state
  of the grid. Default value: `output.txt`.
- `-N/--nb-particles <INTEGER>`: Number of particles. Default is `1`.
- `-n/--nb-steps <INTEGER>`: The number of steps to run. This value
  must be set to a value greater than `0` when GUI is disabled.
- `-x/--gui`: Enable GUI display. By default, no GUI window is
  opened.
- `-s/--seed <INTEGER>`: An optional seed for the random number
  generator to ensure reproducibility.

## Output file format

:::{danger} TODO
:class: readiness-todo

Advise for an output format.
:::

## Optional

### Replay

Add the possibility to play in GUI an output file containing the
movements of particles. No simulation is done. The application
parses the file and replay all movements of all particle in a GUI
window.

Add the following command line argument:

- `-i/--input <PATH>`: The path to a file containing the random
  walks of particles.

### Different movements

Implement other type of particle movements.

#### Asymmetric walk

In an asymmetric random walk, the probabilities of the different
directions are not equal.

Add the following command line argument:

- `-p/--dir-probabilities <FLOAT>,<FLOAT>,<FLOAT>,<FLOAT>`: The
  probabilities (float numbers between `0.0` and `1.0`) for each
  direction in this order: UP,LEFT,BOTTOM,RIGHT. The sum of the
  probabilities must equal to `1.0`. Default is
  `0.25,0.25,0.25,0.25`.

Make a class or structure `Particle` that moves according to these
probabilities.

#### Memory walk

In this model, the previous movements of the particle influence the
probabilities of the possible directions of the next movement.

Add the following command line argument:

- `--memory-walk`: Enable the memory walk model.

Inside the code, when the option `--memory-walk` is enabled, we use a
model that is influenced by the previous movements.
For instance:

- If the previous movement was LEFT, we decrease the probability of
  LEFT by `0.1` and increase the probability of RIGHT by the same
  amount.
- If the previous movement was UP, we decrease the probability of UP
  by `0.1` and increase the probability of BOTTOM by the same
  amount.
- Etc.

We may also implement a more complex model in which we take into
account the last 2 movements.

## Hints

We advise to create the following objects:

- A enum `Movement` that represents the directions of movement: `Up`,
  `Left`, `Bottom`, `Right`.
- A class or structure `Particle` that knows how to move according to
  probabilities.
- A class or structure `PartPath` that stores the successive
  movements of a `Particle` instance.
- A class or structure `Simulation` that knows the `Particle` and
  `PartPath` instances, and can run a step of simulation.
