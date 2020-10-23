- [Convergence](https://github.com/SimpleArt/solver/wiki/methods#convergence)
- [General Methodology](https://github.com/SimpleArt/solver/wiki/methods#general-methodology)
- [Bisection](https://github.com/SimpleArt/solver/wiki/methods#bisection)
- [False Position](https://github.com/SimpleArt/solver/wiki/methods#false-position)
- [Muller](https://github.com/SimpleArt/solver/wiki/methods#muller)
- [Dekker](https://github.com/SimpleArt/solver/wiki/methods#dekker)
- [Brent](https://github.com/SimpleArt/solver/wiki/methods#brent)
- [Chandrupatla](https://github.com/SimpleArt/solver/wiki/methods#chandrupatla)

# Convergence
### Order of Convergence
Let *d<sub>n</sub>* be the number of digits accurate on the *n*th iteration. The order of convergence may be interpreted as

lim<sub>*n* → ∞</sub> ( *d<sub>n</sub>* / *d<sub>n-1</sub>* ), the ratio of the digits accurate.

For example, if the order of convergence for a method is 1.500, then it can be expected that that method gains 50.0% more digits accurate on every iteration eventually.

All methods have an order of convergence of at least 1.000, meaning they will converge.

Assuming the root is simple, the orders of convergence for each of the methods are as follows:

| Method | Order |
| :--- | :---: |
| Bisection | 1.000 |
| False Position | 1.414 |
| Muller | 1.731 |
| Dekker | 1.618 |
| Brent | 1.731 |
| Chandrupatla | 1.731 |

### Rate of Convergence
The rate of convergence is a refinement of the order of convergence. While the order of convergence describes the first term in the error, the rate of convergence describes the second term.

*d<sub>n</sub>* ~ order *d<sub>n-1</sub>* + log(1/rate), where the base of the log depends on what numbering system is used for *d<sub>n</sub>* (e.g. 2 = binary, 10 = base 10).

All methods have an order of at least 1.000, in which case the rate is no greater than 2<sup>-1/5</sup>, meaning every 5 iterations have to at least give one additional bit of accuracy.

The rate of convergence is often complicated and related to how well the root can be linearly approximated for the given function. Because of this and that it is less interesting than the order of convergence, these are not listed out.

# General Methodology
Each method returns *t*, which is used to compute the next point with the formula

*x* = *x*<sub>2</sub> + *t* ( *x*<sub>1</sub> - *x*<sub>2</sub> )

Two edge cases are considered.

1. If *x*<sub>1</sub> - *x*<sub>2</sub> leads to overflow, *t* = 0.5 is set to indicated bisection is used, and *x* = 0 is set.

2. If *f* ( *x* ) is infinite, bisection is used because interpolation is unreliable in this situation.

Except in the first case, when *t* = 0.5 is set, the formula above is used. If *t* = 0.5, then an alternation of arithmetic and geometric means is used. Swap *x*<sub>1</sub> and *x*<sub>2</sub> so that they are sorted by absolute value.

- If arithmetic mean is used and
  - 2 *x*<sub>2</sub> does not overflow then *x* = 0.5 ( *x*<sub>1</sub> + *x*<sub>2</sub> ) is set.
  - Otherwise *x* = 0.5 *x*<sub>1</sub> + 0.5 *x*<sub>2</sub> is set.
- If geometric mean is used and
  - *x*<sub>1</sub> and *x*<sub>2</sub> have different signs, *x*<sub>1</sub><sup>2</sup> doesn't underflow, *x*<sub>2</sub><sup>2</sup> doesn't overflow, then *x* = sign( *x*<sub>1</sub> ) √( *x*<sub>1</sub> *x*<sub>2</sub> ) is set.
  - Otherwise:
    - *x*<sub>1</sub> and *x*<sub>2</sub> have different signs, then *x*<sub>1</sub> = sign( *x*<sub>2</sub> ) *realmin* is set, where *realmin* is the smallest positive float.
    - *x* = sign( *x*<sub>1</sub> ) √| *x*<sub>1</sub> | √| *x*<sub>2</sub> | set.

Finally, an adjustment is made so that searching over intervals smaller than the desired error is avoided. This is done by rounding towards the midpoint of the interval.

*x* = *x* + 0.25 ( *error* + 1e-14 | *x* | ) sign( ( *x*<sub>1</sub> - *x* ) + ( *x*<sub>2</sub> - *x* ) )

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

The midpoint of the bracketing interval is used. The midpoint of two real numbers *x* and *y* is given by the arithmetic mean, 0.5 ( *x* + *y* ). The amount of reals between *x* and *y* that are on the left and right sides of the arithmetic mean are equal, but the amount of floats are not. The "middle" float is given by the geometric mean, √( *x y* ), if *x* and *y* are both positive. To ensure a fast search through both reals and floats, arithmetic and geometric means are alternated when *t* = 0.5. This combination gives convergence in at most 68 iterations when pure bisection is used and at most 408 iterations when other methods are used. The implementation is described above in [General Methodology](https://github.com/SimpleArt/solver/wiki/methods#general-methodology).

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