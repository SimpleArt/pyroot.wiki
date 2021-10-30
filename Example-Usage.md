### [Bring Radical](https://en.wikipedia.org/wiki/Bring_radical)

Bracketing methods are frequently used to give safe guaranteed convergence to polynomial roots. The Bring radical of *a* is given by the root of the following function:

*f* ( *x* ) = *x* <sup>5</sup> + *x* + *a*

The unique root may be easily bounded by -inf and inf. Tighter bounds may be given by 0 and -*a*, an initial estimate of -*a* <sup>1/5</sup> may be used.

```python
from pyroot import sign, solver

inf = float("inf")

def bring_inverse(x):
    """The inverse of the Bring radical is x^5 + x."""
    return (x*x*x*x + 1) * x

def bring_radical_inf(a):
    """Apply the solver from -inf to +inf."""
    return solver(lambda x: bring_inverse(x) + a, -inf, inf)

def bring_radical(a):
    """A more efficient implementation using more accurate estimates and an initial estimate of the root."""
    return solver(lambda x: bring_inverse(x) + a, 0, -a, x=-sign(a) * abs(a)**0.2)
```

Note that `bring_inverse` is written using [Horner's method](https://en.wikipedia.org/wiki/Horner%27s_method). This is useful to ensure evaluation at infinite is accurate.

Some examples of each:

```python
>>> bring_radical_inf(3)
-1.1329975658850653
>>> bring_radical(3)
-1.1329975658850653
>>> x = bring_radical(3)
>>> bring_inverse(x)
-3.0
```

To watch the iterations, we can use `solver_generator` instead.
```python
from pyroot import sign, solver_generator
from tabulate import tabulate

inf = float("inf")

def bring_inverse(x):
    """The inverse of the Bring radical is x^5 + x."""
    return (x*x*x*x + 1) * x

def bring_radical_inf_table(a):
    """Apply the solver from -inf to +inf."""
    def f(x):
        return bring_inverse(x) + a
    iterations = [(i, x, f(x)) for i, x in enumerate(solver_generator(f, -inf, inf))]
    print(tabulate(iterations, ("i", "x", "y")))

def bring_radical_table(a):
    """A more efficient implementation using more accurate estimates and an initial estimate of the root."""
    def f(x):
        return bring_inverse(x) + a
    iterations = [(i, x, f(x)) for i, x in enumerate(solver_generator(f, 0, -a, x=-sign(a) * abs(a)**0.2))]
    print(tabulate(iterations, ("i", "x", "y")))
```

The same examples as before:

```python
>>> bring_radical_inf_table(3)
  i              x               y
---  -------------  --------------
  0  -1.79769e+308  -inf
  1   1.79769e+308   inf
  2   0                3
  3  -1                1
  4  -2.96875       -230.573
  5  -1.98438        -29.7538
  6  -1.49219         -5.89023
  7  -1.24609         -1.25046
  8  -1.14174         -0.0819384
  9  -1.13253          0.00432933
 10  -1.133           -2.02749e-05
 11  -1.133           -1.13589e-10
 12  -1.133            2.37899e-12
 13  -1.133           -2.38032e-12
 14  -1.133            2.22045e-15
 15  -1.133           -2.22045e-15
 16  -1.133            0
>>> bring_radical_table(3)
  i              x               y
---  -------------  --------------
  0   0                3
  1  -3             -243
  2  -1.24573         -1.24573
  3  -1.78006e-307     3
  4  -0.622865         2.28338
  5  -0.934298         1.35379
  6  -1.12068          0.111653
  7  -1.13406         -0.00985025
  8  -1.133           -1.98078e-05
  9  -1.133            9.39296e-10
 10  -1.133           -2.38032e-12
 11  -1.133            2.37899e-12
 12  -1.133            2.22045e-15
 13  -1.133           -2.22045e-15
 14  -1.133            0
```

Perhaps surprisingly one may note that `bring_radical_inf` is only 2 iterations slower than `bring_radical`. To explain, the first 2 iterations are the initial points given. The next iteration for `bring_radical_inf` is to determine the sign of the root. The next iteration is to determine the sign of the order of magnitude of the root (by guessing `-1e0`). The next iteration makes note that the opposing point, `(-1.79769e+308, -inf)`, is of no use to estimating the root, and proceeds to attempt to overestimate the root using only the previous 2 iterations instead. Beyond this, both find the root in roughly the same manner.

Let us make one more comparison, using Newton's method and Brent's method. We change the above code to include additional settings, and define `fprime` as well.

```python
def bring_prime(x):
    """The derivative of `bring_inverse`, equivalent to 5x^4 + 1. Used for Newton's method."""
    return 5 * x * x * x * x + 1

def bring_radical_inf_table(a, **kwargs):
    """Apply the solver from -inf to +inf."""
    def f(x):
        return bring_inverse(x) + a
    iterations = [(i, x, f(x)) for i, x in enumerate(solver_generator(f, -inf, inf, **kwargs))]
    print(tabulate(iterations, ("i", "x", "y")))

def bring_radical_table(a, **kwargs):
    """A more efficient implementation using more accurate estimates and an initial estimate of the root."""
    def f(x):
        return bring_inverse(x) + a
    iterations = [(i, x, f(x)) for i, x in enumerate(solver_generator(f, 0, -a, x=-sign(a) * abs(a)**0.2, **kwargs))]
    print(tabulate(iterations, ("i", "x", "y")))
```

Running `bring_radical_inf_table` once more for Newton's method and Brent's method, we get:

```python
>>> bring_radical_inf_table(3, fprime=bring_prime, method="newton")
  i              x                y
---  -------------  ---------------
  0  -1.79769e+308   -inf
  1   1.79769e+308    inf
  2   0                 3
  3  -4.375         -1604.22
  4  -0.0081663         2.99183
  5  -2.19158         -49.7496
  6  -1                 1
  7  -1.16028          -0.263188
  8  -1.13273           0.00248496
  9  -1.133             1.50044e-08
 10  -1.133            -2.38032e-12
 11  -1.133             2.37899e-12
 12  -1.133             2.22045e-15
 13  -1.133            -2.22045e-15
 14  -1.133             0
>>> bring_radical_inf_table(3, method="brent")
  i              x               y
---  -------------  --------------
  0  -1.79769e+308  -inf
  1   1.79769e+308   inf
  2   0                3
  3  -1                1
  4  -2.96875       -230.573
  5  -1.98438        -29.7538
  6  -1.49219         -5.89023
  7  -1.24609         -1.25046
  8  -1.12305          0.0905091
  9  -1.13354         -0.00502739
 10  -1.133            1.81389e-05
 11  -1.133           -3.55676e-10
 12  -1.133            2.37899e-12
 13  -1.133           -2.38032e-12
 14  -1.133            2.22045e-15
 15  -1.133           -2.22045e-15
 16  -1.133            0
```

And for `bring_radical_table`, we get:

```python
>>> bring_radical_table(3, fprime=bring_prime, method="newton")
  i         x               y
---  --------  --------------
  0   0           3
  1  -3        -243
  2  -1.24573    -1.24573
  3  -1.07702     0.473849
  4  -1.13392    -0.00850935
  5  -1.133       2.62581e-07
  6  -1.133      -2.38032e-12
  7  -1.133       2.37899e-12
  8  -1.133       2.22045e-15
  9  -1.133      -2.22045e-15
 10  -1.133       0
>>> bring_radical_table(3, method="brent")
  i          x               y
---  ---------  --------------
  0   0            3
  1  -3         -243
  2  -1.24573     -1.24573
  3  -0.884571     1.57385
  4  -1.06515      0.563792
  5  -1.14109     -0.0757198
  6  -1.13279      0.00192294
  7  -1.133       -3.99473e-06
  8  -1.133        2.61933e-11
  9  -1.133       -2.38032e-12
 10  -1.133        2.37899e-12
 11  -1.133        2.22045e-15
 12  -1.133       -2.22045e-15
 13  -1.133        0
```

One can see that Newton's method is the fastest for these examples, but it does require the derivative. Brent's method also appears to outperform the default method. This is because both Newton's and Brent's methods are aggressive, and assume the provided function is well-behaved. Indeed, graphing this example affirms this assumption.

![A graph of x^5 + x + 3.](https://i.imgur.com/YrGFpag.jpg)
