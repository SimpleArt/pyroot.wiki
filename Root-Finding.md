# Root Finding

is the process of solving for *x* in the equation

*f* ( *x* ) = 0

which appears in many applications. Root finding may be used to solve equations, find inverse functions, and much more.

Roots do not always exist (ex. *f* ( *x* ) = e<sup>*x*</sup> ), so finding roots can be troublesome. The existence of a root may be guaranteed provided that *f* is continuous and two points are known where *f* ( *x*<sub>1</sub> ) and *f* ( *x*<sub>2</sub> ) have different signs. This occurs whenever the graph of *y* = *f* ( *x* ) passes *through* the *x*-axis.

**Definition:** If *f* ( *x*<sub>1</sub> ) and *f* ( *x*<sub>2</sub> ) have different signs, then [ *x*<sub>1</sub>, *x*<sub>2</sub> ] is called a **bracket** for a root.

Without a bracket, the existence of a root cannot be guaranteed. Consider for example the function *f* ( *x* ) = *x*<sup>2</sup> + *a* for very small *a*. If *a* = 0, the root exists and is *x* = 0, but no bracket exists. If *a* > 0, no root exists. The difference between these two functions may not be measurable if *a* is too small, so the existence of a root is quite questionable in this situation.

## Bracketing Methods

are a class of numerical root finding methods with guaranteed convergence. As the name implies, a bracket is used to guarantee the existence of a root. The bracket is then refined until the length of the bracket is sufficiently small. Slowest case convergence may be bounded by using [binary search](https://github.com/SimpleArt/solver/wiki/Binary-Search), which (sort of) always gives one additional bit of accuracy per iteration. The general procedure involves

1. Compute a point *x* in the bracket (which is usually an estimate of the root or binary search).
2. Compute *f* ( *x* ).
3. Update the bracket based on the sign of *f* ( *x* ).

## Open Methods

are a class of numerical root finding methods without guaranteed convergence. As the name implies, no bracket is used, and the root is iteratively estimated. Although convergence is not guaranteed, open methods are sometimes faster than bracketing methods, especially when given a good initial estimate of the root.

# Optimization

is the process of finding relatively extreme values of *f*. That is to say, it is the task of finding when *f* ( *x* ) is either the smallest or largest value of *f* in a neighborhood of *x*. These points may be found with guaranteed convergence by finding bracketed roots of the derivative of *f*. Equivalently, one may bracket the roots of *f* ( *x* + d*x* ) - *f* ( *x* - d*x* ) for very small d*x* to optimize *f*. Optimization methods have many applications but is mostly of interest here as a root finding technique. Rather than searching for the solution to *f* ( *x* ) = 0, one may instead try to find how close *f* ( *x* ) gets to 0. If it goes past 0, bracketing methods may be used due to a sign change. If it hits 0, or is very close to 0, one may still desire the point depending on the context. If it does not get close to 0 at all, then no root is found.

**Note:** Combined, bracketing and optimization methods cover the possible scenarios for roots: either the graph *y* = *f* ( *x* ) passes through the *x*-axis or gets very close to it. Although optimization boils down to finding roots of the derivative, it is the special case of finding bracketed roots. Because of this, powerful bracketing methods may be used for optimization schemes, which gives a robust root-finding method.

**Note:** Although the concept of using bracketing methods for optimization works, it is suboptimal in terms of speed. Better methods exist, such as Brent's method for optimization. These methods, however, lack some of the finer properties of our bracketing methods, which are easier to manage. This includes improved binary search as well as methods which allow fast convergence even if interpolation performs poorly initially.

# Multi-Dimensional Root Finding and Systems of Equations

WIP.
