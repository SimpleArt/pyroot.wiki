Root-finding has many applications. Usually it is used to solve equations or invert functions. Some examples are shown below.

## Setup

To setup the solver, run the following.

```python
>>> import solver, math
>>> solver.print_iterations = True  # Print intermediate iterations
>>> solver.print_result = True  # Print final result
>>> inf = float('inf')
>>> nan = float('nan')
```

### [Bring Radical](https://en.wikipedia.org/wiki/Bring_radical)

Bracketing methods are frequently used to give safe guaranteed convergence to polynomial roots. The Bring radical of *a* is given by the root of the following function:

*f* ( *x* ) = *x*<sup>5</sup> + *x* + *a*

The unique root may be easily bounded by -inf and inf. Tighter bounds may be given by 0 and -*a*, an initial estimate of -*a*<sup>1/5</sup> may be used.

```python
>>> bring_radical_inf = lambda a: solver.root_in(lambda x: (x*x*x*x+1)*x+a, -inf, inf)
>>> bring_radical = lambda a: solver.root_in(lambda x: (x*x*x*x+1)*x+a, 0, -a, x = -solver.sign(a)*abs(a)**0.2)
```

Note that *f* ( *x* ) is written using [Horner's method](https://en.wikipedia.org/wiki/Horner%27s_method). This is useful to ensure evaluation at infinite is accurate.

An example using each:

```python
>>> bring_radical_inf(3)
f(0.0)  = 3.0
f(-4.505468419248679e+307)      = -inf
f(-0.0025)      = 2.9974999999999024
f(-1.1291830225742e+307)        = -inf
f(-1.6843663460489842e+152)     = -inf
f(-6.505379898724002e+74)       = -inf
f(-1.2784705175366765e+36)      = -3.4154944711146534e+180
f(-5.6676072124069576e+16)      = -5.847883625645094e+83
f(-11933126.867465097)  = -2.4197544060825347e+35
f(-173.15609571667392)  = -155664264818.58813
f(-0.6620888083132845)  = 2.2106836212135605
f(-43.89755451174195)   = -163005306.60992673
f(-5.407088939301177)   = -4624.275387295657
f(-1.899311881146596)   = -23.61549617872235
f(-1.2807003447299403)  = -1.7260843411750422
f(-0.9713945765216124)  = 1.163680579339632
f(-1.1205732993807247)  = 0.11256990907431952
f(-1.132603063658971)   = 0.0036426287128219492
f(-1.132998420652634)   = -7.89739319895233e-06
f(-1.13299756595887)    = -6.818980935463514e-10
f(-1.13299756588506)    = 4.884981308350689e-14
f(-1.1329975658850706)  = -4.884981308350689e-14
22th iteration:
f(-1.1329975658850653) = 0.0
-1.1329975658850653
>>> 
>>> bring_radical(3)
f(-1.2513452669645562)  = -1.3195601799483843
f(-0.0025)      = 2.9974999999999024
f(-1.003392380050711)   = 0.9795302462056825
f(-1.1273688235076336)  = 0.0515466556363493
f(-1.1328810069702822)  = 0.001076715466046707
f(-1.1329978644624947)  = -2.7586227910880723e-06
f(-1.1329975658910871)  = -5.5637272566855245e-11
f(-1.13299756588506)    = 4.884981308350689e-14
f(-1.1329975658850706)  = -4.884981308350689e-14
9th iteration:
f(-1.1329975658850653) = 0.0
-1.1329975658850653
```

### Inverse of [Arithmetic-Geometric Mean](https://en.wikipedia.org/wiki/Arithmetic%E2%80%93geometric_mean)

In many cases, such as with the Bring radical, Newton's method may be used. In some cases, however, the function is not differentiable or the derivative cannot be found easily. The solution to

agm( 1, *x* ) = *a*, *a* > 0

is one such example, where agm is the Arithmetic-Geometric Mean.

We may define the agm as follows:

```python
>>> def bigsqrt(x):
...     if x < 0: return nan
...     elif x == inf: return inf
...     else: return math.sqrt(x)
...
>>> def agm(x, y):
...     if x < 0 or y < 0: return nan
...     if x == 0 or y == 0: return 0
...     if x == inf or y == inf: return inf
...     while abs(x-y) > 1e-15 * x:
...         # Written this way to handle really big values
...         x, y = x/2+y/2, bigsqrt(x)*bigsqrt(y)
...     return x
...
```

Some special values are given by

agm( 1, 0 ) = 0

agm( 1, inf ) = inf

and the tight bound

agm( 1, *a*<sup>2</sup> ) ≥ *a*

And the estimate for large *a*:

agm( 1, *a* log( *a* ) ) ≈ *a*

The inverse agm may be solved for with the following:

```python
>>> inv_agm_inf = lambda a: solver.root_in(lambda x: agm(1, x)-a, 0, inf)
>>> inv_agm = lambda a: solver.root_in(lambda x: agm(1, x)-a, 0, a*a, x = a*math.log(a))
```

An example:

```python
>>> inv_agm_inf(3.14)
f(4.505468419248679e+307)       = 9.970866039465392e+304
f(0.0025)       = -2.9270906023588235
f(1.1291830225742e+307)         = 2.5038297684899843e+304
f(1.6843663460489842e+152)      = 7.518590006711519e+149
f(6.505379898724002e+74)        = 5.884603431514655e+72
f(1.2784705175366765e+36)       = 2.375884372986266e+34
f(5.6676072124069576e+16)       = 2227756965607895.2
f(11933126.867465097)   = 1060139.4547419841
f(173.15609571667392)   = 38.44574173071693
f(0.6620888083132845)   = -2.317656493551202
f(43.89755451174195)    = 10.20072377617062
f(5.407088939301177)    = -0.39314755787541467
f(15.0697795957424)     = 2.6301647864855178
f(6.622904103417896)    = 0.022113618751251618
f(6.538371832193484)    = -0.006267741940221949
f(6.557021171454783)    = -4.928150141303433e-07
f(6.5570226383011825)   = -3.184119634624949e-13
f(6.557022638302149)    = 6.661338147750939e-15
f(6.557022638302111)    = -5.773159728050814e-15
19th iteration:
f(6.557022638302128) = -4.440892098500626e-16
6.557022638302128
>>> 
>>> inv_agm(3.14)
f(3.604341740728682)    = -1.0445220987220547
f(6.388442079327336)    = -0.056774160176538135
f(6.574975202143354)    = 0.0060299749844427986
f(6.557027062998839)    = 1.4865601385416483e-06
f(6.557022638314796)    = 4.25570689799315e-12
f(6.55702263830211)     = -5.773159728050814e-15
f(6.557022638302145)    = 5.773159728050814e-15
7th iteration:
f(6.5570226383021275) = -4.440892098500626e-16
6.5570226383021275
```


