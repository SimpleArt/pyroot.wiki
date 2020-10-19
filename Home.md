# Welcome to the solver wiki!

The purpose of this package is to provide methods that give solutions to two main classes of numerical problems, root-finding and optimization, with guaranteed convergence, under certain conditions.

**Root-finding** is the task of solving *f* ( *x* ) = 0. Convergence to a solution may be guaranteed if two points, *x*<sub>1</sub> and *x*<sub>2</sub>, are known, where *f* ( *x* ) has different signs at those points. Roots which do not have this behavior cannot be found with guaranteed convergence, but optimization allows one to find how close *f* ( *x* ) can get to 0.

**Optimization** is the task of finding extreme values, a.k.a. local extrema, of *f* ( *x* ), which is when *f* ( *x* + d*x* ) ≈ *f* ( *x* - d*x* ) for very small d*x*. Convergence to a solution may be guaranteed if two points, *x*<sub>1</sub> and *x*<sub>2</sub>, are known, where *f* ( *x* ) is increasing on one side and decreasing on the other. This is measured either by a given derivative function or an estimate using *f* ( *x* + d*x* ) - *f* ( *x* - d*x* ). To find the extrema, root-finding is then used.

# Example

![Example plot](https://i.imgur.com/nrIDo0c.jpg)

The above plot shows a function with two roots and two extreme values, where one of the roots is an extreme value. The root on the right may be bracketed using an initial bracket such as [0, 2]. The root on the left may be bracketed using an initial bracket such as [0, -2]. Note that `solver.root_in` should be used on the right root but `solver.optimize` should be used on the left root. There is also an extreme value bracketed by [0, 2], which occurs at *x* = 0.6.

# Properties

Shared properties of these methods are as follows:

- `solver.root_in` uses one function evaluation per iteration.
- `solver.optimize` uses one derivative evaluation per iteration, which is two function evaluations if the derivative is not given. This may mean optimization is two times slower than expected.
- The bracket always shrinks.
- Convergence is guaranteed because the bracketing interval halves at least every 5 iterations.<sup><1,2></sup>
- Infinitely large initial brackets may be used, as well as initial points where *f* ( *x* ) is infinite.<sup><3></sup>
- Brackets do not care about the order, [-3, 2] and [2, -3] are the same.
- If the initial bracket is [ *x*, *y* ] where *x* and *y* are infinite then 0 is checked as the first point.
- If the bracket is [ *x*, *y* ], where *x* is infinite and *y* is not, then:
  - If *x* and *y* have the same signs, then the next point is 2*y* + sign( *y* ).
  - If *x* and *y* have different signs, then the next point is sign( *x* ).

<sup><1></sup>To guarantee convergence, bisection, a.k.a. binary search, is used after 4 consecutive iterations without the bracketing interval halving.

<sup><2></sup>To avoid unnecessary binary search when the root is actually being approached rapidly, a combination of methods (including an Illinois-like method) is tried to bring the estimate of the root towards x1.

<sup><3></sup>Optimization when *g* ( *x* ) is infinite will lead to unexpected or incorrect results if *x* is finite and *g* has to be numerically estimated. Often at such points the slope on either side of *x* has different signs. For example, *g* ( *x* ) = 1 / *x*<sup>2</sup> has +∞ slope on the left of *x* = 0 and -∞ slope on the right of *x* = 0. If, however, *x* is infinite, then there is only one "side", meaning the slope can be chosen accordingly with correct sign. Likewise, if *x* is infinite but *g* ( *x* ) is not, it is assumed that the slope is 0 for a horizontal asymptote.

# [Usage](https://github.com/SimpleArt/solver/wiki/Example-Usage)

`solver.root_in(f, x1, x2, {method, iterations, error, f1, f2})`

`solver.optimize(g, x1, x2, {method, iterations, error, f})`

`@params`
- `g`: the searched function for the local extrema.
- `f`: the searched function for the root. Represents the derivative of `g` for `solver.optimize`.
- `x1, x2`: initial bracket.
- `method`: string name of the method used for `solver.root_in`.
- `iterations`: limit on the number of iterations before binary search is used instead of the chosen method.
- `error`: desired error of `|x1-x2|`.
- `f1, f2`: optional initial values of `f(x1)` and `f(x2)`.

To enable/disable printed iterations, set `solver.print_flag = True/False`.

`@methods`
```python
bracketing_method_dict = {
    'bisection'      : bisection,
    'binary search'  : bisection,
    'regula falsi'   : secant,
    'false position' : secant,
    'secant'         : secant,
    'muller'         : newton_quadratic,
    'quadratic'      : newton_quadratic,
    'dekker'         : dekker,
    'brent'          : brent,
    'chandrupatla'   : chandrupatla  # default
}
```