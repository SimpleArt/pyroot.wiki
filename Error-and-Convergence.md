Absolute Error
--------------
There are two main types of error. The absolute error is defined as the distance from the root and is bounded by | *x* - *y* |. This gives one way to terminate and is often the type of error a user wants. To guarantee this error is halved, the [arithmetic mean (AM)](https://github.com/SimpleArt/solver/wiki/Binary-Search#arithmetic-mean-am) is used.

Relative Error
--------------
Although absolute error is simple to understand, it does not actually match the structure of floating point numbers and misses the concept of significant figures. The relative error is defined as the absolute error divided by the absolute value of the root and is estimated by | *x*<sub>1</sub> - *x*<sub>2</sub> | / (0.5 | *x*<sub>1</sub> + *x*<sub>2</sub> |). There are several interpretations of the relative error. One interpretation is it measures the number of significant figures to which the root is found. Another intuitive interpretation is it measures how close the ratio *x*<sub>1</sub> / *x*<sub>2</sub> is to 1. To guarantee this error is halved (sort of), the [geometric mean (GM)](https://github.com/SimpleArt/solver/wiki/Binary-Search#geometric-mean-gm) is used.

Order of Convergence
--------------------
Let *d<sub>n</sub>* be the number of digits accurate on the *n*th iteration. The order of convergence may be defined as

order = lim<sub>*n* &rightarrow; &infin;</sub> *d*<sub>*n*</sub><sup>1/*n*</sup>,

which is often interpreted as an approximation in the form of

*d*<sub>*n* + 1</sub> &approx; order &times; *d*<sub>*n*</sub> .

For example, if the order of convergence for a method is 1.500, then it can be expected that that method gains 50% more digits accurate on every iteration eventually.

In terms of the absolute error, the order is often interpreted as an approximation in the form of

| *&epsilon;*<sub>*n* + 1</sub> | &approx; | *&epsilon;*<sub>*n*</sub> |<sup>order</sup>

All methods have an order of convergence of at least 1.000, meaning they will converge.

### Orders of Convergence for `pyroot`

Assuming the root is simple, the orders of convergence for each of the methods in `pyroot` are as follows:

| Method | Order | Root of |
| :--- | :---: | :---: |
| Bisection | 1.000 | *x* - 1 |
| False Position | 1.414 | *x*<sup>2</sup> - 2 |
| Newton\* | 2.291 | *x*<sup>15</sup> - 63*x*<sup>10</sup> - 3*x*<sup>5</sup> + 1 |
| Muller | 1.731 | *x*<sup>12</sup> - 9 *x* <sup>8</sup> + 1 |
| Dekker | 1.618 | *x*<sup>2</sup> - *x* - 1 |
| Brent | 1.731 | *x*<sup>12</sup> - 9*x*<sup>8</sup> + 1 |
| Chandrupatla | 1.731 | *x*<sup>12</sup> - 9*x*<sup>8</sup> + 1 |
| Chandrupatla-Quadratic | 1.731 | *x*<sup>12</sup> - 9*x*<sup>8</sup> + 1 |
| Chandrupatla-Mixed | 1.731 | *x*<sup>12</sup> - 9*x*<sup>8</sup> + 1 |

<sub>\*Note: Newton's method requires the derivative `fprime`. If `fprime` is counted as another function evaluation, and function evaluations are used for the number of iterations, Newton's method drops down to an order of &approx;1.513.</sub>

### Orders of Convergence for Originals

In terms of their original variants (as bracketing methods), without the `pyroot.solver` implementation, the orders of convergence are as follows:

| Method | Order | Root of |
| :--- | :---: | :---: |
| Bisection | 1.000 | *x* - 1 |
| False Position | 1.000 | *x* - 1 |
| Newton\* | 2.000 | *x* - 2 |
| Muller | 1.618 | *x* <sup>2</sup> - *x* - 1 |
| Dekker | 1.618 | *x* <sup>2</sup> - *x* - 1 |
| Brent | 1.618 | *x* <sup>2</sup> - *x* - 1 |
| Chandrupatla | 1.618 | *x* <sup>2</sup> - *x* - 1 |
| Chandrupatla-Quadratic | N/A | Experimental |
| Chandrupatla-Mixed | N/A | Experimental |

The significant decrease in performance is due to the possibility that one of the bracketing points does not remain stuck. When this occurs, the interpolation methods degenerate into a secant approximation using 2 converging points on one side of the root.

Rate of Convergence
-------------------
The rate of convergence is a refinement of the order of convergence. While the order of convergence describes the first term in the error, the rate of convergence describes the second term, in the refined approximation formulas:

*d*<sub>*n* + 1</sub> &approx; order &times; *d*<sub>*n*</sub> - log(rate),

*&epsilon;*<sub>*n* + 1</sub> &approx; rate &times; *&epsilon;*<sub>*n*</sub><sup>order</sup>,

where the base of the log depends on what numbering system is used for *d<sub>n</sub>* (e.g. 2 = binary, 10 = base 10) i.e. *d*<sub>*n*</sub> = -log<sub>base</sub>( *&epsilon;*<sub>*n*</sub> ).

The rate of convergence is particularly relevant when the order is 1, because that is when the rate of convergence controls how fast it converges. Outside of this however, the rate of convergence is usually very complicated and hardly worth a mention, and thus are omitted from here.

Analysis
--------
A brief analysis of the orders of convergences shown in the tables above are provided here.

Let us denote the following variables:
- *x*<sub>&star;</sub> denotes the root.
- *x&#770;*<sub>&star;</sub> denotes the next estimate of the root.
- *x*<sub>1</sub> denotes the opposing estimate of the root.
- *x*<sub>2</sub> denotes the last estimate of the root.
- *x*<sub>3</sub> denotes the last removed from *x*<sub>[1, 2]</sub>.
- *&epsilon;*<sub>*i*</sub> denotes *x*<sub>&star;</sub> - *x*<sub>*i*</sub> , the **signed errors** of *x*<sub>*i*</sub> .
- *&epsilon;&#770;*<sub>*i*</sub> denotes *x&#770;*<sub>&star;</sub> - *x*<sub>*i*</sub> , the **approximate signed errors** of *x*<sub>*i*</sub> .
- *d*<sub>*i*</sub> denotes -log( *&epsilon;*<sub>*i*</sub> ), the digits of accuracy for *x*<sub>*i*</sub> .
- *d&#770;*<sub>*i*</sub> denotes -log( *&epsilon;&#770;*<sub>*i*</sub> ), the digits of accuracy for *x&#770;*<sub>*i*</sub> .

## Bisection
On every iteration, bisection halves the error. Thus, it is easy to see that the order is 1 and the rate is 0.5.

## Interpolation Methods
Newton's interpolation formula provides an easy way to understand the error behavior when dealing with interpolation methods. It gives us the approximation

*f* ( *x*<sub>&star;</sub> ) = *f*<sub>[ *i* ]</sub> + *f*<sub>[ *i* ,   *j* ]</sub> *&epsilon;*<sub>*i*</sub> + *f*<sub>[ *i* ,   *j* ,   *k* ]</sub> *&epsilon;*<sub>*i*</sub> *&epsilon;*<sub>*j*</sub> + *O* (*&epsilon;*<sub>*i*</sub> *&epsilon;*<sub>*j*</sub> *&epsilon;*<sub>*k*</sub>)

where *f*<sub>[ *i* ]</sub>, *f*<sub>[ *i* ,   *j* ]</sub>, and *f*<sub>[ *i* ,   *j* ,   *k* ]</sub> are values depending on their respective *x*<sub>*i*</sub> . This inverts itself to provide the following estimates for the root (depending on the points used):

Using *x*<sub>[1, 2]</sub>:
- *f* ( *x*<sub>&star;</sub> ) = *f*<sub>[2]</sub> + *f*<sub>[1, 2]</sub> *&epsilon;*<sub>2</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> ).
- *x&#770;*<sub>&star;</sub> = *x*<sub>&star;</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> ).

Using *x*<sub>[2, 3]</sub>:
- *f* ( *x*<sub>&star;</sub> ) = *f*<sub>[2]</sub> + *f*<sub>[2, 3]</sub> *&epsilon;*<sub>2</sub> + *O* ( *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).
- *x&#770;*<sub>&star;</sub> = *x*<sub>&star;</sub> + *O* ( *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).

Using *x*<sub>[1, 2, 3]</sub>:
- *f* ( *x*<sub>&star;</sub> ) = *f*<sub>[2]</sub> + *f*<sub>[2, 3]</sub> *&epsilon;*<sub>2</sub> + *f*<sub>[1, 2, 3]</sub> *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).
- *x&#770;*<sub>&star;</sub> = *x*<sub>&star;</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).

Now we may construct the orders of convergence for methods using polynomial interpolation (a slight modification but equivalent result follows from inverse polynomial interpolation as well).

Furthermore, by extending these methods out with 1 extra point, we may also make note of what the **sign of the error** is, which is crucial for knowing whether *x&#770;*<sub>&star;</sub> will replace *x*<sub>1</sub> or *x*<sub>2</sub>. In fact, we can argue that in the worst case it will always replace *x*<sub>2</sub>, assuming *f*<sub>[...]</sub> doesn't change signs, which is asymptotically the case except when higher order derivatives are vanishing at the root.

### False Position (Original)
The false position method uses only *x*<sub>[1, 2]</sub>. Expanding one step further, we may see that we have

- *f* ( *x*<sub>&star;</sub> ) = *f*<sub>[2]</sub> + *f*<sub>[1, 2]</sub> *&epsilon;*<sub>2</sub> + *f*<sub>[1, 2, 3]</sub> *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).
- *x&#770;*<sub>&star;</sub> = *x*<sub>&star;</sub> + *C* *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> + *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> *&epsilon;*<sub>3</sub> ).

Assuming *C* does not asymptotically change signs (unless *f* ''( *x* ) happens to change signs at *x*<sub>&star;</sub> ), we may see that *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> is always negative. This means *x&#770;*<sub>&star;</sub> will always have the same sign for the error, and *f* ( *x&#770;*<sub>&star;</sub> ) will always have fixed sign. This should intuitively match a sketch of the false position method.

Since the sign of the error asymptotically never changes, this means *x&#770;*<sub>&star;</sub> must be replacing *x*<sub>2</sub>, leaving *x*<sub>1</sub> as a constant. Since the error term is *C* *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub>, this implies that we have *&epsilon;*<sub>2</sub> &approx; *C* *&epsilon;*<sub>1</sub> *&epsilon;*<sub>3</sub> from the previous iteration, meaning the error decreases by a factor of *C* *&epsilon;*<sub>1</sub> every iteration, giving an order of magnitude of 1.

We now formalize this in an easier format for analysis. By throwing away constants and considering *d*<sub>*i*</sub> , we can tackle *d*<sub>1</sub>, *d*<sub>2</sub>, and *d*<sub>3</sub> in terms of their previous iterations.

- *d*<sub>1</sub> remains the same.
- *d*<sub>2</sub> is the sum of *d*<sub>1</sub> and *d*<sub>2</sub> (i.e. *&epsilon;*<sub>2</sub> := *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> ).
- *d*<sub>3</sub> is the previous *d*<sub>2</sub>.

Expressed as a matrix, this is the same as multiplying by

```python
[[1, 0, 0],
 [1, 1, 0],
 [0, 1, 0]]
```

whose largest eigenvalue is 1, the order of this method.

### False Position (`pyroot`)
The `pyroot` implementation is the same as the original, except after 3 iterations of failing to update *x*<sub>1</sub>, it forces an update by modifying the value of *f*<sub>[1, 2]</sub>. This asymptotically increases error for the next iteration from *O* ( *&epsilon;*<sub>1</sub> *&epsilon;*<sub>2</sub> ) to *O* ( *&epsilon;*<sub>2</sub> ), but forces the sign of the error to change, and hence updates *x*<sub>1</sub>. This leads to, on every 4th iteration, the following matrix

```python
[[0, 1, 0],  # The new x1 is the previous x2.
 [0, 1, 0],  # The new x2 has O(e2) error.
 [1, 0, 0]]  # The last value removed is the previous x1.
```

which after multiplying 1 iteration of this with 3 iterations of the other gives the matrix gives

```python
# SWAP @ KEEP @ KEEP @ KEEP =
[[3, 1, 0]
 [3, 1, 0]
 [1, 0, 0]]
```

which has a largest eigenvalue of 4. Thus, the order of convergence is 4<sup>1/4</sup>.

### Dekker (Original)
Dekker's method is a particularly interesting one. Rather than using only *x*<sub>[1, 2]</sub>, it uses both *x*<sub>[1, 2]</sub> and *x*<sub>[2, 3]</sub>. Specifically, it uses *x*<sub>2</sub> with the previous *x*<sub>2</sub>, which may become either *x*<sub>1</sub> or *x*<sub>3</sub>. As such, iterations are really just *x&#770;* and *x*<sub>2</sub>, with matrix given by

```python
[[1, 1],
 [1, 0]]
```

which has largest eigenvalue (1 + 5<sup>1/2</sup>) / 2 &approx; 1.618, the order of this method.

### Dekker (`pyroot`)
The `pyroot` implementation is the same as the original, except it forces sign changes if they do not occur.