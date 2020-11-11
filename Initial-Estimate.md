In many instances, known brackets for a root are not tight, but an initial estimate for the root may be known. For example, if many similar equations must be solved in sequence, it may be possible to estimate each solution by the previous solution.

### Usage:

```python
solver.root_in(f, x1, x2, x = initial_estimate)
```

### [Super Square Root](https://en.wikipedia.org/wiki/Tetration#Square_super-root)

The super square root of *a* is given by the solution to the equation

*x<sup>x</sup>* = *a*, where *a* ≥ e<sup>-1/e</sup> and *x* ≥ 1/e

It is simple enough to bound the solution by 1/e and *a*. An estimate of the solution may be given by log( 1 + *a* ).

Note that [bigpow](https://github.com/SimpleArt/solver/wiki/Big-Functions#bigpow) is used to avoid overflow.

```python
>>> def bigpow(x, a):
...     if a < 0:
...         res = bigpow(x, -a)
...         if res == 0: return inf
...         else: return 1/res
...     elif a < 1 or x < solver.realmax**(1/a):
...         return x**a
...     else:
...         return (inf*solver.sign(x))**a
... 
>>> ssqrt = lambda a: solver.root_in(lambda x: bigpow(x, x)-a, 1/math.e, a, x = math.log(1+a))
>>> 
>>> ssqrt(100)
f(4.629158318133363)    = 1104.2434044621323
f(1.4392821583129523)   = -98.31105062367506
f(3.0342202382231576)   = -70.9840316454184
f(3.83168927817826)     = 71.93737627642392
f(3.432954758200709)    = -30.988052354067847
f(3.581496955878789)    = -3.5325875855902495
f(3.596676871375278)    = -0.13856836824705
f(3.597294260686355)    = 0.0021062583561501924
f(3.597285025082755)    = 3.5168058332146757e-07
f(3.597285023540406)    = -2.6432189770275727e-12
f(3.597285023540429)    = 2.6290081223123707e-12
11th iteration:
f(3.5972850235404175) = -1.4210854715202004e-14
3.5972850235404175
```

### [Bring Radical](https://en.wikipedia.org/wiki/Bring_radical)

The Bring radical of *a* is given by the root of the following function:

*f* ( *x* ) = *x*<sup>5</sup> + *x* + *a*

The unique root may be easily bounded by 0 and -*a*, an initial estimate of -*a*<sup>1/5</sup> may be used when | *a* | > 1, otherwise *a*<sup>5</sup> - *a* may be used.

Note that *f* ( *x* ) is written using [Horner's method](https://en.wikipedia.org/wiki/Horner%27s_method). This is useful to ensure evaluation at infinite is accurate.

```python
>>> bring_radical = lambda a: solver.root_in(lambda x: (x*x*x*x+1)*x+a, 0, -a, x = -solver.sign(a)*abs(a)**0.2 if abs(a) > 1 else a**5-a)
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
