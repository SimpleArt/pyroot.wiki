Example usage with *f* ( *x* ) = ( *x* + 1.6 )<sup>2</sup> ( *x* - 1.7 )

![Plot of (x+1.6)^2 (x-1.7)](https://i.imgur.com/nrIDo0c.jpg)

Roots: -1.6 and 1.7

Extreme values: -1.6 and 0.6

### Setup

```python
>>> import solver
>>> solver.print_result = True
>>> solver.print_iterations = True
>>> inf = float('inf')
>>> def f(x):
...     return (x+1.6)*(x+1.6)*(x-1.7)
... 
```

Remark: Root-finding for polynomials can be done with infinite bounds when written with products, such as with [Horner's method](https://en.wikipedia.org/wiki/Horner's_method). This is recommended because python does not natively support exponentiation with infinite floats but does support multiplication with infinite floats.

### Root In

Notice that *f* (-∞) = -∞ and *f* (∞) = ∞, so [-∞, ∞] gives a bracket for a root.

```python
>>> solver.root_in(f, -inf, inf)
f(0.0)  = -4.352
f(8.988465674311579e+307)       = inf
f(2.5)  = 13.448
f(2.5e-15)      = -4.352000000000007
f(1.2499999999999958)   = -3.655125000000024
f(1.7677669529663727)   = 0.7686029034768064
f(1.6875467135500188)   = -0.13459466408357182
f(1.7003305347419064)   = 0.0036002444466964943
f(1.6999998273777228)   = -1.8798564013762462e-06
f(1.7000000000004671)   = 5.087610333022515e-12
f(1.6999999999999933)   = -7.254197242900745e-14
f(1.7000000000000066)   = 7.254197242900803e-14
12th iteration: 1.7000000000000002
1.7000000000000002
```

### Optimize
Note: *f* refers to the derivative when printing with optimization. *g* refers to the original function, who's final value is shown.

Notice that *f* ( *x* ) is increasing at ±∞ but decreasing at 0, so [0, ∞] and [0, -∞] give brackets for extreme values.

For the first bracket, we converge to roughly 0.6, a local minimum.

```python
>>> solver.optimize(f, 0, inf)
f(8.988465674311579e+307)       = inf
f(2.5)  = 1.635899991470069e-06
f(2.5e-09)      = -5.759999943677485e-08
f(1.249999995625)       = 2.500874978217382e-07
f(5.590419947942102e-05)        = -5.759986443365506e-08
f(0.6250279499122398)   = 5.429664717837568e-09
f(0.005911151911647101)         = -5.758160792623812e-08
f(0.31546954762326956)  = -4.301659828342963e-08
f(0.4702487450921328)   = -2.3696062001477003e-08
f(0.6033362071528673)   = 7.071454533047472e-10
f(0.5999746744761165)   = -5.346834086594754e-12
f(0.6000000222103032)   = 5.329070518200751e-15
f(0.5999999929726602)   = -1.7763568394002505e-15
f(0.600000004283171)    = 0.0
14th iteration: 0.600000004283171

g(0.600000004283171)    = -5.324000000000002
0.600000004283171
```

For the second bracket, we converge to roughly -1.6, a double root.

```python
>>> solver.optimize(f, 0, -inf)
f(-8.988465674311579e+307)      = inf
f(-2.5)         = 5.858999965191458e-07
f(-2.5e-09)     = -5.759999943677485e-08
f(-1.249999995625)      = -8.741250029364878e-08
f(-1.767766956792194)   = 6.596691153049061e-08
f(-1.5088834824808057)  = -2.892553763525485e-08
f(-1.6089236812061005)  = 3.0855840625620967e-09
f(-1.5998441806299504)  = -5.347021555848138e-11
f(-1.6000001760461064)  = 6.041903253958382e-14
f(-1.5999999934997011)  = -2.2309025573683927e-15
f(-1.6000000065000002)  = 2.2308000870231796e-15
11th iteration: -1.6

g(-1.6)         = -0.0
-1.6
```