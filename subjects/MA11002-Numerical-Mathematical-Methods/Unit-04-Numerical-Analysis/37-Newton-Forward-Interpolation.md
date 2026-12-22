# Lesson 37 — Newton's Forward Interpolation Formula

## 1. What is interpolation?

Interpolation estimates the value of a function at a point lying **within** the range of the given data.

For example, if a table gives values at \(x=1,2,3,4\), interpolation can estimate the value at \(x=2.5\).

Newton's forward formula is especially convenient when:
- the \(x\)-values are equally spaced;
- the required value is near the beginning of the table.

## 2. Difference table reminder

For equally spaced values with spacing \(h\),

$$
\Delta y_0=y_1-y_0,\qquad
\Delta^2y_0=\Delta y_1-\Delta y_0.
$$

Continue this process to obtain higher differences.

## 3. Newton's forward formula

Let the tabulated values be

$$
x_0,\ x_1,\ x_2,\ldots
$$

with common spacing \(h\). Define

$$
\boxed{u=\frac{x-x_0}{h}.}
$$

Then Newton's forward interpolation formula is

$$
\boxed{
\begin{aligned}
f(x)=y_0
&+u\Delta y_0
+\frac{u(u-1)}{2!}\Delta^2y_0\\
&+\frac{u(u-1)(u-2)}{3!}\Delta^3y_0+\cdots
\end{aligned}
}
$$

Every difference in this formula is taken from the **first entry** of its corresponding difference row.

### Meaning of the symbols

- \(x\): the point where we want an estimate.
- \(x_0\): the first tabulated input.
- \(h\): common spacing between inputs.
- \(u\): normalized distance from \(x_0\).
- \(y_0\): first function value.
- \(\Delta y_0,\Delta^2y_0,\ldots\): first entries of the forward-difference rows.

## 4. Worked example

Use the following table to estimate \(f(0.5)\).

| \(x\) | \(y\) |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 5 |
| 3 | 10 |

### Step 1: Construct the forward-difference table

First differences:

$$
2-1=1,\quad 5-2=3,\quad 10-5=5.
$$

Second differences:

$$
3-1=2,\quad 5-3=2.
$$

The table is

| \(x\) | \(y\) | \(\Delta y\) | \(\Delta^2y\) |
|---:|---:|---:|---:|
| 0 | 1 | 1 | 2 |
| 1 | 2 | 3 | 2 |
| 2 | 5 | 5 | |
| 3 | 10 | | |

### Step 2: Calculate \(u\)

Here \(x_0=0\), \(h=1\), and \(x=0.5\).

$$
u=\frac{0.5-0}{1}=0.5.
$$

### Step 3: Apply the formula

The second differences are constant, so terms beyond the second difference are zero.

$$
\begin{aligned}
f(0.5)
&=y_0+u\Delta y_0
+\frac{u(u-1)}{2}\Delta^2y_0\\
&=1+(0.5)(1)
+\frac{(0.5)(-0.5)}{2}(2)\\
&=1+0.5-0.25.
\end{aligned}
$$

Therefore,

$$
\boxed{f(0.5)=1.25.}
$$

## 5. How to decide whether to use Newton forward

Use Newton forward when:
1. the input values are equally spaced;
2. the required point is near the beginning of the table;
3. forward differences can be constructed reliably.

If the required point is near the end, Newton backward interpolation is often more convenient.

## 6. Common mistakes

1. Using \(u=(x-x_n)/h\) in the forward formula. The forward formula uses \(x_0\).
2. Using differences from the bottom of the table instead of the first entries.
3. Forgetting factorials such as \(2!\) and \(3!\).
4. Applying the formula when the \(x\)-values are not equally spaced.
5. Using too many terms when higher differences are zero.

## 7. Practice questions

1. What spacing condition is required for Newton's forward formula?
2. Write the definition of \(u\).
3. Which entries of the difference table are used?
4. For \(x_0=2\), \(h=0.5\), and \(x=2.2\), calculate \(u\).
5. When is Newton's backward formula usually preferred?

### Answer check

1. The \(x\)-values must be equally spaced.
2. \(u=(x-x_0)/h\).
3. The first entries of the forward-difference rows.
4. \(u=(2.2-2)/0.5=0.4\).
5. When the required point is near the end of the table.

## 8. Quick revision

- Equal spacing is essential.
- Forward interpolation is most convenient near the beginning.
- Calculate \(u=(x-x_0)/h\).
- Use \(y_0,\Delta y_0,\Delta^2y_0,\ldots\).
- Check the difference table before substituting.

**Next:** Newton's backward interpolation formula, which is suited to points near the end of a table.
