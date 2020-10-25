- [Absolute Error](https://github.com/SimpleArt/solver/wiki/Error-and-Convergence#Absolute-Error)
- [Relative Error](https://github.com/SimpleArt/solver/wiki/Error-and-Convergence#Relative-Error)
- [Order of Convergence](https://github.com/SimpleArt/solver/wiki/Error-and-Convergence#Order-of-Convergence)
- [Rate of Convergence](https://github.com/SimpleArt/solver/wiki/Error-and-Convergence#Rate-of-Convergence)

# Absolute Error
There are two main types of error. The absolute error is defined as the distance from the root and is bounded by | *x* - *y* |. This gives one way to terminate and is often the type of error a user wants. To guarantee this error is halved, the [arithmetic mean (AM)](https://github.com/SimpleArt/solver/wiki/Binary-Search#Arithmetic-Mean-(AM)) is used.

# Relative Error
Although absolute error is simple to understand, it does not actually match the structure of floating point numbers and misses the concept of significant figures. The relative error is defined as the absolute error divided by the absolute value of the root and is estimated by | *x*<sub>1</sub> - *x*<sub>2</sub> | / (0.5 | *x*<sub>1</sub> + *x*<sub>2</sub> |). There are several interpretations of the relative error. One interpretation is it measures the number of significant figures to which the root is found. Another intuitive interpretation is it measures how close the ratio *x*<sub>1</sub> / *x*<sub>2</sub> is to 1. To guarantee this error is halved, the [geometric mean (GM)](https://github.com/SimpleArt/solver/wiki/Binary-Search#Geometric-Mean-(GM)) is used.

# Order of Convergence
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

# Rate of Convergence
The rate of convergence is a refinement of the order of convergence. While the order of convergence describes the first term in the error, the rate of convergence describes the second term.

*d<sub>n</sub>* ~ order *d<sub>n-1</sub>* + log(1/rate), where the base of the log depends on what numbering system is used for *d<sub>n</sub>* (e.g. 2 = binary, 10 = base 10).

All methods have an order of at least 1.000, in which case the rate is no greater than 2<sup>-1/5</sup>, meaning every 5 iterations have to at least give one additional bit of accuracy.

The rate of convergence is often complicated and related to how well the root can be linearly approximated for the given function. Because of this and that it is less interesting than the order of convergence, these are not listed out.