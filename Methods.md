- [General Methodology](https://github.com/SimpleArt/solver/wiki/Methods#general-methodology)
- [Binary Search](https://github.com/SimpleArt/solver/wiki/Methods#binary-search)
- [False Position](https://github.com/SimpleArt/solver/wiki/Methods#false-position)
- [Muller](https://github.com/SimpleArt/solver/wiki/Methods#muller)
- [Dekker](https://github.com/SimpleArt/solver/wiki/Methods#dekker)
- [Brent](https://github.com/SimpleArt/solver/wiki/Methods#brent)
- [Chandrupatla](https://github.com/SimpleArt/solver/wiki/Methods#chandrupatla)
- [Quadratic Safe](https://github.com/SimpleArt/solver/wiki/Methods#quadratic-safe)
- [Chandrupatla Mixed](https://github.com/SimpleArt/solver/wiki/Methods#chandrupatla-mixed)

# General Methodology

### Next Computed Point

Each method returns *t*, which is used to compute the next point with the formula

*x* = *x*<sub>2</sub> + *t* ( *x*<sub>1</sub> - *x*<sub>2</sub> )

If *t* = 0.5 is set, then [Binary Search](https://github.com/SimpleArt/solver/wiki/Binary-Search) is used instead.

### Tolerance

Finally, an adjustment is made so that searching over intervals smaller than the desired error is avoided. This is done by rounding towards the midpoint of the interval.

*x* = *x* + 0.25 ( *error*<sub>abs</sub> + *error*<sub>rel</sub> | *x* | ) sign( ( *x*<sub>1</sub> - *x* ) + ( *x*<sub>2</sub> - *x* ) )

### Guaranteed Convergence

At the end of each iteration, a new value of *t* is chosen. To guarantee convergence, several additional measures are checked. The bracketing interval is said to fail to bisect if

- *x* / *y* < 1/8 where | *x* | < | *y* | are the bracketing points.
- Binary search is not used and | *x* - *y* | does not decrease by a factor of 1/2.
- [Geometric Mean](https://github.com/SimpleArt/solver/wiki/Binary-Search#geometric-mean) is used and | *x* - *y* | does not decrease by a factor of 3/4.

Otherwise the bracketing interval succeeds to bisect. If the bracketing interval fails to bisect for:

- 3 iterations, then
  - The Illinois method is tried by using 0.5 *f* ( *x*<sub>1</sub> ).
  - If a quarter of the limit of iterations for the given method are used up, or the Illinois method has no effect, then *t* is doubled.
    - If *t* ≥ 1, then *t* is decreased by 1.
  - If *t* > 0.5, then *t* = 0.5 to avoid going too far.
- More than 3 iterations, or *t* is out of bounds, then
  - *t* = 0.5 is forced.

# Binary Search
*a.k.a. bisection*

*order = 1.000*

A midpoint of the bracketing interval is used to halve either the absolute or relative errors. To halve the absolute error, the traditional arithmetic mean is used. To halve the relative error, the geometric mean is used. To ensure both are eventually halved, the two types of means used are alternated. See [Binary Search](https://github.com/SimpleArt/solver/wiki/Binary-Search) for more details.

return *t* = 0.5

![Plot of binary search](https://i.imgur.com/CkuSeDd.jpg)

# False Position
*a.k.a. Regula Falsi and Secant*

*order = 1.414*

The root is estimated using a secant line through *x*<sub>1</sub> and *x*<sub>2</sub>.

return *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

![Plot of false position](https://i.imgur.com/NYwT6eK.jpg)

# Muller
*a.k.a. Quadratic*

*order = 1.731*

The root is estimated using a quadratic interpolation through *x*<sub>1</sub>, *x*<sub>2</sub>, and *x*<sub>3</sub>. The root of the interpolating quadratic is computed with 2 iterations of Newton's method from the side of [ *x*<sub>1</sub>, *x*<sub>2</sub >] that is guaranteed to converge to the bracketed root.

*a* = ( *f* ( *x*<sub>1</sub> ) - *f* ( *x*<sub>2</sub> ) ) / ( *x*<sub>1</sub> - *x*<sub>2</sub> )

*c* = ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>2</sub> ) ) / ( *x*<sub>3</sub> - *x*<sub>2</sub> )

*b* = ( *a* - *c* ) / ( *x*<sub>1</sub> - *x*<sub>3</sub> )

if *b* is 0:

- return *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

if *b* and *f* ( *x*<sub>1</sub> ) have the same sign:

- *r* = *x*<sub>1</sub>

else:

- *r* = *x*<sub>2</sub>

repeat two times:

- *r* -= ( *f* ( *x*<sub>2</sub> ) + *a* ( *r* - *x*<sub>1</sub> ) + *b* ( *r* - *x*<sub>1</sub> ) ( *r* - *x*<sub>2</sub> ) ) / ( *a* + *b* ( ( *r* - *x*<sub>1</sub> ) + ( *r* - *x*<sub>2</sub> ) ) )

return *t* = ( *r* - *x*<sub>2</sub> ) / ( *x*<sub>1</sub> - *x*<sub>2</sub> )

![Plot of Muller's method](https://i.imgur.com/3xtvLra.jpg)

# Dekker

*order = 1.618*

The root is estimated using a secant line through *x*<sub>2</sub> and either *x*<sub>1</sub> or *x*<sub>3</sub>. If *x*<sub>1</sub> is closer to *x*<sub>2</sub> than *x*<sub>1</sub> or *f* ( *x*<sub>2</sub> ) = *f* ( *x*<sub>3</sub> ), then *x*<sub>1</sub> is used. Otherwise *x*<sub>3</sub> is used.

if *f* ( *x*<sub>2</sub> ) = *f* ( *x*<sub>3</sub> ) or *t* ≥ 0.5: return *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

else: return *t* = ( *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>3</sub> ) ) ) ( ( *x*<sub>2</sub> - *x*<sub>3</sub> ) / ( *x*<sub>2</sub> - *x*<sub>1</sub> ) )

![Plot of Dekker's method](https://i.imgur.com/Twmcnfd.jpg)

# Brent
*a.k.a. Brent-Dekker and fzeroin*

*order = 1.731*

When possible, inverse quadratic interpolation through *x*<sub>1</sub>, *x*<sub>2</sub>, and *x*<sub>3</sub> is used. If division by zero would occur, a secant line through *x*<sub>1</sub> and *x*<sub>2</sub> is used instead. Some conditions are then checked to use binary search instead if interpolation does not appear to be converging fast enough.

*l* = ( *x*<sub>3</sub> - *x*<sub>2</sub> ) / ( *x*<sub>1</sub> - *x*<sub>2</sub> )

*a* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>1</sub> ) - *f* ( *x*<sub>2</sub> ) )

*b* = *f* ( *x*<sub>3</sub> ) / ( *f* ( *x*<sub>1</sub> ) - *f* ( *x*<sub>3</sub> ) )

*c* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>2</sub> ) )

*d* = *f* ( *x*<sub>1</sub> ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>1</sub> ) )

*t* = *a b* + *c d l*

if division by zero occurs:

- *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

if *t* < 0 or *t* > 1 or either

1. (binary search was last used and *t* | *x*<sub>1</sub> - *x*<sub>2</sub> | > 0.5 | *x*<sub>2</sub> - *x*<sub>3</sub> | )

2. (interpolation was last used and *t* | *x*<sub>1</sub> - *x*<sub>2</sub> | > 0.5 | *x*<sub>3</sub> - *x*<sub>4</sub> |)

- *t* = 0.5

return *t*

![Plot of Brent's method](https://i.imgur.com/6FtwkSd.jpg)

# Chandrupatla
*order = 1.731*

Chandrupatla's method is very similar to [Brent's method](https://github.com/SimpleArt/solver/wiki/Methods#brent). The main difference is its more intelligent attempt at deciding when to use interpolation or binary search. Often Chandrupatla's method will be found to be more robust than Brent's method because it requires the three points ( *x*<sub>1</sub>, *x*<sub>2</sub>, *x*<sub>3</sub> ) to be close to a straight line in order to use inverse quadratic interpolation. This is done by first rescaling *x* and *y* so that the points lie in the unit square:

*x* = ( *x*<sub>2</sub> - *x*<sub>1</sub> ) / ( *x*<sub>3</sub> - *x*<sub>1</sub> )

*y* = ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>1</sub> ) )

- If *x*<sup>2</sup> < *y* and ( 1 - *x* )<sup>2</sup> < 1 - *y*, then [inverse quadratic interpolation](https://github.com/SimpleArt/solver/wiki/Methods#brent) is used.
- Otherwise *t* = 0.5 is used to indicate binary search should be used.

The closer the points ( *x*<sub>1</sub>, *x*<sub>2</sub>, *x*<sub>3</sub> ) form a straight line, the closer the point ( *x*, *y* ) will be to the straight line *y* = *x*. Chandrupatla's method accepts interpolation if ( *x*, *y* ) lies in the shaded region in the graph below.

![Plot of Chandrupatla's acceptance region](https://i.imgur.com/3hIDaE7.jpg)

# Quadratic Safe
*a.k.a. Chandrupatla quadratic, Chandrupatla Muller, and Muller safe*

*order = 1.731*

The Quadratic Safe method is a modification of [Chandrupatla's method](https://github.com/SimpleArt/solver/wiki/Methods#chandrupatla) to fit [Muller's method](https://github.com/SimpleArt/solver/wiki/Methods#muller). The same rescaling is used, but instead of testing for inverse quadratic inequalities, quadratic inequalities are used.

*x* = ( *x*<sub>2</sub> - *x*<sub>1</sub> ) / ( *x*<sub>3</sub> - *x*<sub>1</sub> )

*y* = ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>1</sub> ) )

- If *y*<sup>2</sup> < *x* and ( 1 - *y* )<sup>2</sup> < 1 - *x*, then [quadratic interpolation](https://github.com/SimpleArt/solver/wiki/Methods#muller) is used. Unlike Muller's method, an additional iteration of Newton's method is used because it is more likely that the quadratic root is accurate.
- Otherwise *t* = 0.5 is used to indicate binary search should be used.

The closer the points ( *x*<sub>1</sub>, *x*<sub>2</sub>, *x*<sub>3</sub> ) form a straight line, the closer the point ( *x*, *y* ) will be to the straight line *y* = *x*. The Quadratic Safe method accepts interpolation if ( *x*, *y* ) lies in the shaded region in the graph below.

![Plot of Quadratic Safe's acceptance region](https://i.imgur.com/9wPyEDx.jpg)

# Chandrupatla Mixed
*order = 1.731*

The Chandrupatla Mixed method is a combination of [Chandrupatla's method](https://github.com/SimpleArt/solver/wiki/Methods#chandrupatla) with [Quadratic Safe](https://github.com/SimpleArt/solver/wiki/Methods#quadratic-safe). This is done by diagonally dividing the unit square into 4 diagonal quadrants, and then choosing the method which is most accepting in that quadrant.

*x* = ( *x*<sub>2</sub> - *x*<sub>1</sub> ) / ( *x*<sub>3</sub> - *x*<sub>1</sub> )

*y* = ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>1</sub> ) )

- If *y* ( 1 - *y* ) < *x* ( 1 - *x* ), then Quadratic Safe is used.

- Otherwise Chandrupatla's method is used.

Like with [Quadratic Safe](https://github.com/SimpleArt/solver/wiki/Methods#quadratic-safe), 3 iterations of Newton's methods is used to find the root of the interpolating quadratic because it can be expected that the root is accurate.

The region of acceptance for interpolation is shown as an overlap of Chandrupatla's and Quadratic Safe's. It can be seen that Chandrupatla's method is used when on the left or right sides, while Quadratic Safe is used when on the upper and lower sides of the unit square.

![Plot of Chandrupatla Mixed's acceptance region](https://i.imgur.com/6LBdfRs.jpg)
