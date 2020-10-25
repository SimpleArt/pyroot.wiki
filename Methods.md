- [General Methodology](https://github.com/SimpleArt/solver/wiki/methods#general-methodology)
- [Bisection](https://github.com/SimpleArt/solver/wiki/methods#bisection)
- [False Position](https://github.com/SimpleArt/solver/wiki/methods#false-position)
- [Muller](https://github.com/SimpleArt/solver/wiki/methods#muller)
- [Dekker](https://github.com/SimpleArt/solver/wiki/methods#dekker)
- [Brent](https://github.com/SimpleArt/solver/wiki/methods#brent)
- [Chandrupatla](https://github.com/SimpleArt/solver/wiki/methods#chandrupatla)

# General Methodology

### Next Computed point.

Each method returns *t*, which is used to compute the next point with the formula

*x* = *x*<sub>2</sub> + *t* ( *x*<sub>1</sub> - *x*<sub>2</sub> )

Two edge cases are considered.

1. If *x*<sub>1</sub> - *x*<sub>2</sub> leads to overflow, *t* = 0.5 is set to indicated bisection is used, and *x* = 0 is set.

2. If *f* ( *x* ) is infinite, bisection is used because interpolation is unreliable in this situation.

Except in the first case, when *t* = 0.5 is set, the formula above is used.

### Binary Search

If *t* = 0.5, then an alternation of arithmetic and geometric means is used.

- If arithmetic mean is used, then *x* = 0.5 ( *x*<sub>1</sub> + *x*<sub>2</sub> ) is set.
- If geometric mean is used, then *x* = sign( *x*<sub>1</sub> ) √( *x*<sub>1</sub> *x*<sub>2</sub> ) is set.

To avoid under-/over-flow, these formulas are rewritten

- 0.5 *x*<sub>1</sub> + 0.5 *x*<sub>2</sub>
- sign( *x*<sub>1</sub> ) √| *x*<sub>1</sub> | √| *x*<sub>2</sub> |

when needed. If the geometric mean is used and *x*<sub>1</sub>, *x*<sub>2</sub> have different signs, the smaller of the two is replaced by the smallest positive float times the sign of the other before square rooting.

### Tolerance

Finally, an adjustment is made so that searching over intervals smaller than the desired error is avoided. This is done by rounding towards the midpoint of the interval.

*x* = *x* + 0.25 ( *error* + 10<sup>-14</sup> | *x* | ) sign( ( *x*<sub>1</sub> - *x* ) + ( *x*<sub>2</sub> - *x* ) )

### Guaranteed Convergence

At the end of each iteration, a new value of *t* is chosen. To guarantee convergence, several additional measures are checked.

- If the bracketing interval fails to halve for 3 iterations, then
  - The Illinois method is tried by using 0.25 *f* ( *x*<sub>1</sub> ).
  - If a quarter of the limit of iterations for the given method are used up, or the Illinois method has no effect, then *t* is quadrupled.
  - If *t* > 0.5, then *t* = 0.5 to avoid going too far.
- If the bracketing interval fails to halve for 4 iterations, or *t* is out of bounds, then
  - *t* = 0.5 is forced.
  - This may be run twice in a row if the geometric mean is used first but the interval does not halve.

# Bisection
*a.k.a. binary search*

*order = 1.000*

A midpoint of the bracketing interval is used to halve either the absolute or relative errors. To halve the absolute error, the traditional arithmetic mean is used. To halve the relative error, the geometric mean is used. To ensure both are eventually halved, the two types of means used are alternated. This combination gives convergence in at most 68 iterations when pure bisection is used and at most 351 iterations when other methods are used as well. The implementation is described above in [General Methodology](https://github.com/SimpleArt/solver/wiki/methods#general-methodology).

return *t* = 0.5

![Plot of bisection](https://i.imgur.com/CkuSeDd.jpg)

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

When possible, inverse quadratic interpolation through *x*<sub>1</sub>, *x*<sub>2</sub>, and *x*<sub>3</sub> is used. If division by zero would occur, a secant line through *x*<sub>1</sub> and *x*<sub>2</sub> is used instead. Some conditions are then checked to use bisection instead.

*l* = ( *x*<sub>3</sub> - *x*<sub>2</sub> ) / ( *x*<sub>1</sub> - *x*<sub>2</sub> )

*a* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>1</sub> ) - *f* ( *x*<sub>2</sub> ) )

*b* = *f* ( *x*<sub>3</sub> ) / ( *f* ( *x*<sub>1</sub> ) - *f* ( *x*<sub>3</sub> ) )

*c* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>2</sub> ) )

*d* = *f* ( *x*<sub>1</sub> ) / ( *f* ( *x*<sub>3</sub> ) - *f* ( *x*<sub>1</sub> ) )

*t* = *a b* + *c d l*

if division by zero occurs:

- *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

if *t* < 0 or *t* > 1 or either

1. (bisection was last used and *t* | *x*<sub>1</sub> - *x*<sub>2</sub> | > 0.5 | *x*<sub>2</sub> - *x*<sub>3</sub> | )

2. (interpolation was last used and *t* | *x*<sub>1</sub> - *x*<sub>2</sub> | > 0.5 | *x*<sub>3</sub> - *x*<sub>4</sub> |)

- *t* = 0.5

return *t*

![Plot of Brent's method](https://i.imgur.com/6FtwkSd.jpg)