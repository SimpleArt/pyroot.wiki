- [Bisection](https://github.com/SimpleArt/solver/wiki/methods#bisection)
- [False Position](https://github.com/SimpleArt/solver/wiki/methods#false-position)
- [Muller](https://github.com/SimpleArt/solver/wiki/methods#muller)
- [Dekker](https://github.com/SimpleArt/solver/wiki/methods#dekker)
- [Brent](https://github.com/SimpleArt/solver/wiki/methods#brent)
- [Chandrupatla](https://github.com/SimpleArt/solver/wiki/methods#chandrupatla)

Each method returns *t*, which is used to compute the next point with the formula

*x* = *x*<sub>1</sub> + *t* ( *x*<sub>2</sub> - *x*<sub>1</sub> )

# Bisection
a.k.a. binary search

The midpoint of the bracketing interval is used.

![Plot of bisection](https://i.imgur.com/CkuSeDd.jpg)

### Formula
return *t* = 0.5

# False Position
a.k.a. Regula Falsi and Secant

The root is estimated using a secant line through *x*<sub>1</sub> and *x*<sub>2</sub>.

![Plot of false position](https://i.imgur.com/NYwT6eK.jpg)

### Formula
return *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

# Muller
a.k.a. Quadratic

The root is estimated using a quadratic interpolation through *x*<sub>1</sub>, *x*<sub>2</sub>, and *x*<sub>3</sub>. The root of the interpolating quadratic is computed with 2 iterations of Newton's method from the side of [ *x*<sub>1</sub>, *x*<sub>2</sub >] that is guaranteed to converge to the bracketed root.

![Plot of Muller's method](https://i.imgur.com/3xtvLra.jpg)

### Formula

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

# Dekker

The root is estimated using a secant line through *x*<sub>2</sub> and either *x*<sub>1</sub> or *x*<sub>3</sub>. If *x*<sub>3</sub> is closer to *x*<sub>2</sub> than *x*<sub>1</sub> and *f* ( *x*<sub>2</sub> ) ≠ *f* ( *x*<sub>3</sub> ), then *x*<sub>3</sub> is used. Otherwise *x*<sub>1</sub> is used.

![Plot of Dekker's method](https://i.imgur.com/Twmcnfd.jpg)

### Formula
if *f* ( *x*<sub>2</sub> ) = *f* ( *x*<sub>3</sub> ) or *t* ≥ 0.5: return *t* = *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>1</sub> ) )

else: return *t* = ( *f* ( *x*<sub>2</sub> ) / ( *f* ( *x*<sub>2</sub> ) - *f* ( *x*<sub>3</sub> ) ) ) ( ( *x*<sub>2</sub> - *x*<sub>3</sub> ) / ( *x*<sub>2</sub> - *x*<sub>1</sub> ) )

# Brent
a.k.a. Brent-Dekker and fzeroin

When possible, inverse quadratic interpolation through *x*<sub>1</sub>, *x*<sub>2</sub>, and *x*<sub>3</sub> is used. If division by zero would occur, a secant line through *x*<sub>1</sub> and *x*<sub>2</sub> is used instead. Some conditions are then checked to use bisection instead.

![Plot of Brent's method](https://i.imgur.com/6FtwkSd.jpg)

### Formula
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