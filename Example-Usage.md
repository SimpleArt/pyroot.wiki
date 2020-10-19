Example usage with *f* ( *x* ) = ( *x* + 1.6 )<sup>2</sup> ( *x* - 1.7 )

![Plot of (x+1.6)^2 (x-1.7)](https://i.imgur.com/nrIDo0c.jpg)

Roots: -1.6 and 1.7

Extreme values: -1.6 and 0.6

### Setup

```python
>>> import solver
>>> inf = float('inf')
>>> def f(x):
...     if x < -1e100: return -inf
...     if x > +1e100: return +inf
...     else: return (x+1.6)*(x+1.6)*(x-1.7)
... 
>>> solver.print_flag = True
```

### Root In

Notice that *f* (-∞) = -∞ and *f* (∞) = ∞, so [-∞, ∞] gives a bracket for a root.

```python
>>> solver.root_in(f, -inf, inf)
f(0.0)  = -4.352
f(1.0)  = -4.732
f(3.0)  = 27.507999999999996
f(2.0)  = 3.888000000000001
f(1.5)  = -1.9219999999999997
f(1.7450536314739893)   = 0.5041223740307685
f(1.69841417219006)     = -0.01725307082940174
f(1.7000102879900225)   = 0.00011203690990886066
f(1.6999999995413932)   = -4.994227050525101e-09
f(1.7000000000000042)   = 4.594324920503835e-14
f(1.6999999999999957)   = -4.594324920503811e-14
1.6999999999999997
```

### Optimize
Note: *f* refers to the derivative when printing with optimization. *g* refers to the original function, who's final value is shown.

Notice that *f* ( *x* ) is increasing at ±∞ but decreasing at 0, so [0, ∞] and [0, -∞] give brackets for extreme values.

For the first bracket, we converge to roughly 0.6, a local minimum.

```python
>>> solver.optimize(f, 0, inf)
f(1.0)  = 1.2480000055603568e-07
f(0.5)  = -1.8899997122900913e-08
f(0.75)         = 3.701249884358049e-08
f(0.5924102220079581)   = -1.589854470296359e-09
f(0.6002226099380388)   = 4.702460643102313e-11
f(0.599999567731446)    = -9.325873406851315e-14
f(0.6000000117987012)   = 4.440892098500626e-15
f(0.5999999891121643)   = 0.0

g(0.5999999891121643)   = -5.324000000000001
0.5999999891121643
```

For the second bracket, we converge to roughly -1.6, a double root.

```python
>>> solver.optimize(f, 0, -inf)
f(-1.0)         = -1.1520000020581733e-07
f(-3.0)         = 1.2096000059358403e-06
f(-2.0)         = 1.871999996128082e-07
f(-1.5)         = -3.15000000875032e-08
f(-1.75)        = 5.816250012169455e-08
f(-1.5949568855678788)  = -1.7234798693586831e-09
f(-1.6000897387619262)  = 3.080066246974002e-11
f(-1.5999999242129557)  = -2.60101119774442e-14
f(-1.6000000025000465)  = 8.580159556221001e-16
f(-1.599999997499996)   = -8.580013280777936e-16

g(-1.5999999999999999)  = -1.6270256170183368e-31
-1.5999999999999999
```