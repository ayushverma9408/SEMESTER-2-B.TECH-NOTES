# Lesson 36 — Finite Differences and Difference Operators

## 1. Why do we need finite differences?

In calculus, differentiation measures how a function changes over an extremely small change in its input.

In numerical analysis, we often know only a table of function values. We may not have a formula for the function, or we may want to estimate its rate of change from measured data.

Finite differences measure changes between values separated by a fixed interval.

## 2. Equally spaced data

Suppose values are known at

$$
x_0,\ x_1,\ x_2,\ldots
$$

with equal spacing

$$
h=x_{i+1}-x_i.
$$

Let

$$
y_i=f(x_i).
$$

For example, if the input values are \(0,1,2,3\), the common interval is \(h=1\).

The equal-spacing condition is important for the standard difference table and Newton's forward/backward interpolation formulas.

## 3. Forward difference

The first forward difference is

$$
\boxed{\Delta y_i=y_{i+1}-y_i.}
$$

It subtracts the current value from the next value.

The second forward difference is

$$
\Delta^2y_i=\Delta y_{i+1}-\Delta y_i.
$$

Similarly,

$$
\Delta^3y_i=\Delta(\Delta^2y_i).
$$

In general, each new difference row is obtained by subtracting adjacent entries in the previous row.

## 4. Backward difference

The first backward difference is

$$
\boxed{\nabla y_i=y_i-y_{i-1}.}
$$

The second backward difference is

$$
\nabla^2y_i=\nabla y_i-\nabla y_{i-1}.
$$

Backward differences are especially useful when interpolation is performed near the end of a data table.

## 5. Central difference

The central difference operator is defined by

$$
\boxed{
\delta y_i=y_{i+\frac12}-y_{i-\frac12}.
}
$$

It compares values on either side of the central point. Central differences are useful in numerical differentiation and interpolation formulas based around a central data point.

## 6. Shift operator

The shift operator \(E\) moves a function value forward by one interval:

$$
Ey_i=y_{i+1}.
$$

Repeated application gives

$$
E^2y_i=y_{i+2}.
$$

The identity operator leaves the value unchanged:

$$
Iy_i=y_i.
$$

In operator algebra, \(I\) is often written simply as \(1\).

## 7. Relations between operators

Using the shift operator,

$$
\boxed{\Delta=E-1.}
$$

Why? Apply both sides to \(y_i\):

$$
(E-1)y_i=y_{i+1}-y_i=\Delta y_i.
$$

Similarly,

$$
\boxed{\nabla=1-E^{-1}.}
$$

Since \(E^{-1}y_i=y_{i-1}\),

$$
(1-E^{-1})y_i=y_i-y_{i-1}.
$$

The central difference operator can be written as

$$
\boxed{\delta=E^{1/2}-E^{-1/2}.}
$$

Here \(E^{1/2}\) represents a shift by half an interval.

## 8. Worked example: construct a forward difference table

Given

| \(x\) | \(y=x^2\) |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |

Calculate the forward differences.

**First differences**

$$
\Delta y: 1-0=1,\quad
4-1=3,\quad
9-4=5,\quad
16-9=7.
$$

**Second differences**

$$
\Delta^2y: 3-1=2,\quad
5-3=2,\quad
7-5=2.
$$

**Third differences**

$$
\Delta^3y: 2-2=0,\quad 2-2=0.
$$

The completed table is

| \(x\) | \(y\) | \(\Delta y\) | \(\Delta^2y\) | \(\Delta^3y\) |
|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 2 | 0 |
| 1 | 1 | 3 | 2 | 0 |
| 2 | 4 | 5 | 2 | |
| 3 | 9 | 7 | | |
| 4 | 16 | | | |

Notice that the second differences are constant and the third differences are zero. This is expected for a quadratic polynomial.

## 9. Important observations

For equally spaced values of a polynomial:

- A constant polynomial has zero first differences.
- A linear polynomial has constant first differences.
- A quadratic polynomial has constant second differences.
- A cubic polynomial has constant third differences.

These patterns help us understand the degree of a polynomial from a difference table.

## 10. Difference table: how to avoid mistakes

1. Check that the \(x\)-values are equally spaced.
2. Calculate each first difference as next value minus current value.
3. Calculate each higher row using adjacent entries from the previous row.
4. Keep the entries aligned with the correct starting index.
5. Recheck arithmetic before using the table for interpolation.

## 11. Practice questions

1. Define the forward difference operator.
2. Define the backward difference operator.
3. If \(y_i=10\) and \(y_{i+1}=15\), find \(\Delta y_i\).
4. If \(y_i=15\) and \(y_{i-1}=10\), find \(\nabla y_i\).
5. Express \(\Delta\) in terms of \(E\).
6. What is the second forward difference of the sequence \(0,1,4,9,16\)?
7. What is the degree suggested by a constant second difference?

### Answer check

1. \(\Delta y_i=y_{i+1}-y_i\).
2. \(\nabla y_i=y_i-y_{i-1}\).
3. \(5\).
4. \(5\).
5. \(\Delta=E-1\).
6. \(2,2,2\).
7. Degree 2, for polynomial data with the expected exact pattern.

## 12. Quick revision

- Forward difference: next minus current.
- Backward difference: current minus previous.
- Central difference: right half-step minus left half-step.
- Shift operator moves the index.
- \(\Delta=E-1\), \(\nabla=1-E^{-1}\).
- Constant \(n\)-th differences indicate polynomial degree \(n\), when the data follow a polynomial exactly.

**Next:** Newton's forward interpolation formula and its derivation.
