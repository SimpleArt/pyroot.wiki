# Welcome to the solver wiki!

The purpose of this package is to provide methods that give solutions to two main classes of numerical problems, root-finding and optimization, with guaranteed convergence, under certain conditions.

**Root-finding** is the task of solving *f* ( *x* ) = 0. Convergence to a solution may be guaranteed if two points, *x*<sub>1</sub> and *x*<sub>2</sub>, are known, where *f* ( *x* ) has different signs at those points. Roots which do not have this behavior cannot be found with guaranteed convergence, but optimization allows one to find how close *f* ( *x* ) can get to 0.

**Optimization** is the task of finding extreme values, a.k.a. local extrema, of *f* ( *x* ), which is a solution to *f* ( *x* + d*x* ) = *f* ( *x* - d*x* ) as d*x* approaches 0. This may be estimated by taking very small d*x*, based on the desired error. Convergence to a solution may be guaranteed if two points, *x*<sub>1</sub> and *x*<sub>2</sub>, are known, where *f* ( *x* ) is increasing on one side and decreasing on the other. This is measured either by a given derivative function or an estimate using *f* ( *x* + d*x* ) - *f* ( *x* - d*x* ). To find the extrema, root-finding is then used.

# Example

![Example plot](https://i.imgur.com/nrIDo0c.jpg)

The above plot shows a function with two roots and two extreme values, where one of the roots is an extreme value. The root on the right may be bracketed using an initial bracket such as [0, 2]. The root on the left may be bracketed using an initial bracket such as [0, -2]. Note that `solver.root_in` should be used on the right root but `solver.optimize` should be used on the left root. There is also an extreme value bracketed by [0, 2], which occurs at *x* = 0.6.

# Properties

Shared properties of these methods are as follows:

- `solver.root_in` uses one function evaluation per iteration.
- `solver.optimize` uses one derivative evaluation per iteration, which is two function evaluations if the derivative is not given. This may mean optimization is two times slower than expected.
- If *f* ( *x* ) does not change sign, then:
  - One iteration of the secant method is used.
  - If the points are close to the root, the returned result is likely also very close to the root.
  - The returned result is outside of the bracketing interval.
- Convergence is guaranteed in at most 254 iterations (or at most 115 iterations with default settings).
  - To guarantee convergence, binary search, is used after 4 consecutive iterations without the bracketing interval halving.
  - To avoid unnecessary binary search when the root is actually being approached rapidly, a combination of methods (including an Illinois-like method) is tried to bring the estimate of the root towards x1.
- Infinitely large initial brackets may be used, as well as initial points where *f* ( *x* ) is infinite.
  - Infinite brackets are rounded inwards to the nearest finite float.
  - Optimization when *g* ( *x* ) is infinite will lead to unexpected or incorrect results if *x* is finite and *g* has to be numerically estimated. Often at such points the slope on either side of *x* has different signs. For example, *g* ( *x* ) = 1 / *x*<sup>2</sup> has +∞ slope on the left of *x* = 0 and -∞ slope on the right of *x* = 0. If, however, *x* is infinite, then there is only one "side", meaning the slope can be chosen accordingly with correct sign. Likewise, if *x* is infinite but *g* ( *x* ) is not, it is assumed that the slope is 0 for a horizontal asymptote.
- Brackets do not care about the order, [-3, 2] and [2, -3] are the same.

# [Usage](https://github.com/SimpleArt/solver/wiki/Example-Usage)

`solver.root_in(f, x1, x2, {method, iterations, abs_err_1, rel_err_1, abs_err_2, rel_err_2, safe_start, f1, f2})`

`solver.optimize(g, x1, x2, {method, iterations, abs_err_1, rel_err_1, abs_err_2, rel_err_2, safe_start, f})`

`@params`
- `g`: the searched function for the local extrema.
- `f`: the searched function for the root. Represents the derivative of `g` for `solver.optimize`.
- `x1, x2`: initial bracket.
- `method`: string name of the method used for `solver.root_in`.
- `iterations`: limit on the number of iterations before binary search is used instead of the chosen method.
- `abs_err_1`: desired absolute error of `|x1-x2|`.
- `rel_err_1`: desired relative error of `|x1-x2|`.
- `abs_err_2, rel_err_1`: initial errors used for tolerance.
- `safe_start`: use bisection if True (recommended) or secant if False on the first iteration.
- `f1, f2`: optional initial values of `f(x1)` and `f(x2)`.

Options which can be enabled/disabled for additional usage:

- `solver.print_iterations = True` to see intermediate iterations.
- `solver.print_result = True` to see final result.
- `solver.return_iterations` to return the number of iterations instead of the root. (For testing.)

`@methods`
```python
bracketing_method_dict = {
    'bisection'              : bisection,
    'binary search'          : bisection,
    'regula falsi'           : secant,
    'false position'         : secant,
    'secant'                 : secant,
    'muller'                 : newton_quadratic,
    'quadratic'              : newton_quadratic,
    'dekker'                 : dekker,
    'brent'                  : brent,
    'iq'                     : brent,
    'inverse quadratic'      : brent,
    'chandrupatla'           : chandrupatla,
    'chandrupatla quadratic' : chandrupatla_quadratic,
    'quadratic safe'         : chandrupatla_quadratic,
    'chandrupatla mixed'     : chandrupatla_mixed       # default
}
```
