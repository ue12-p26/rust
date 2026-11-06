(handson-montecarlo)=
# Monte Carlo Simulation

The [Monte Carlo method](https://en.wikipedia.org/wiki/Monte_Carlo_method)
consists in repetitive random sampling. The random samplings being
independent, the method can be easily parallelized.

In this hands-on, we apply the method on the computation of $\pi$.

## Computation of PI using randomness

- In a 1x1 square, we draw the corresponding quadrant of the unit
  circle.
- The area of the quadrant is $\frac{\pi R^2}{4}=\frac{\pi}{4}$,
  while the area of the square is $1$. Thus their ratio is
  $\frac{\pi}{4}$
- We draw $N$ random points $(x, y)$ where $0 \leq x \leq 1$ and
  $0 \leq y \leq 1$.
- We compute the distance $\sqrt{x^2+y^2}$ to origin for each point
  (tip: we do not need to square root).
- We count the number of points $n$ that are inside the quadrant
  ($distance<=1$).
- The ratio $\frac{n}{N}\approx\frac{\pi}{4}$.

## Objective

Write a program named `compute-pi` that computes $\pi$ in parallel
using threads.

Each thread must generates random numbers and contribute to the
final computation of $\pi$ made by the main thread.

The program must accept *at least* the following command line
arguments:

- `-o/--output <PATH>`: The output file in which to write the
  result. `-` is the default and means to print on
  [standard output](https://en.wikipedia.org/wiki/Standard_streams).
- `-n/--nb-threads <INTEGER>`: The number of threads to run.
- `-N/--nb-draws <INTEGER>`: The number of random draws for each
  thread.
- `-x/--gui`: Enable [GUI](https://en.wikipedia.org/wiki/Graphical_user_interface)
  display. By default, no GUI window is opened.
- `-s/--seed <INTEGER>`: An optional seed for the random number
  generator to ensure reproducibility.

## GUI

When [GUI](https://en.wikipedia.org/wiki/Graphical_user_interface) is
enabled, the program must open a window that displays:

- The square.
- The quadrant.
- The random points as they are generated, in green for points
  inside the quadrant, and in red for others.
- Under the graphic:
  - The number of drawn points.
  - The number of drawn points inside the quadrant.
  - The approximation of $\pi$.
