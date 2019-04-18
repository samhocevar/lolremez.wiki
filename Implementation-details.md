## Current implementation

LolRemez implements the **Remez algorithm**.

For more information about the algorithm, the [Wikipedia article](https://en.wikipedia.org/wiki/Remez_algorithm) has some useful information, but I found the documentation from the [Boost library’s implementation](https://www.boost.org/doc/libs/1_46_1/libs/math/doc/sf_and_dist/html/math_toolkit/backgrounders/remez.html) to be a lot better.

It is built of the following bricks:

  * An [arbitrary precision](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic) number (*bignum*) implementation, provided by [Lol Engine](https://github.com/lolengine/lol).
  * A [linear system](https://en.wikipedia.org/wiki/System_of_linear_equations) solver; I use simple [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination) because this part of the process is not a bottleneck.
  * An [extrema-finding](https://en.wikipedia.org/wiki/Maxima_and_minima) algorithm; I use [successive parabolic interpolation](https://en.wikipedia.org/wiki/Successive_parabolic_interpolation) for now, but may be switching to [Brent’s method](https://en.wikipedia.org/wiki/Brent%27s_method) later.
  * A [root-finding](https://en.wikipedia.org/wiki/Root-finding_algorithm) algorithm; I use the [midpoint algorithm](https://en.wikipedia.org/wiki/Bisection_method) for now (experiments with [*regula falsi*](https://en.wikipedia.org/wiki/False_position_method) have not been conclusive yet)

## Further work

Bignum multiplication is the \#1 bottleneck in LolRemez. It could be improved using [Karatsuba multiplication](https://www.algorithmist.com/index.php/Karatsuba_Multiplication) but that’s a pretty difficult task.
 
One big limitation with LolRemez is that, when working with *float* variables, converting the minimax polynomial’s coefficients to `float` does not necessarily provide the best possible polynomial. The presentation [*Polynomial approximation and floating-point numbers*](http://algo.inria.fr/seminars/sem06-07/chevillard-slides.pdf) (Chevillard) are a good starting point to understand *why* and also what we can do to improve LolRemez.

Another challenge is approximating higher dimension functions. The paper [*An extension of ChebFun to two dimensions*](http://www.chebfun.org/publications/Chebfun2paper.pdf) (Townsend, Trefethen) pointed me to a method for finding good 2D polynomial approximations.