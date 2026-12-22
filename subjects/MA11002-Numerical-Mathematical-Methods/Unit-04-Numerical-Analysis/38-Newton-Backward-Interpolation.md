# Lesson 38 — Newton's Backward Interpolation Formula

## 1. When do we use backward interpolation?

Newton's backward interpolation estimates a value inside a table of equally spaced data.

It is particularly convenient when the required value is near the **last entry** of the table.

The main difference from Newton's forward formula is the reference point:
- forward interpolation starts from the first row;
- backward interpolation starts from the last row.

## 2. Backward differences

The first backward difference is

$$
\nabla y_i=y_i-y_{i-1}.
$$

The second backward difference is

$$
\nabla^2y_i=\nabla y_i-\nabla y_{i-1}.
$$

For Newton's backward formula, use the **last entries** of the backward-difference rows.

## 3. Newton's backward formula

Let the last tabulated input be \(x_n\), and let the common spacing be \(h\). Define

$$
\boxed{p=\frac{x-x_n}{h}.}
$$

Then

$$
\boxed{
\begin{aligned}
f(x)=y_n
&+p\nabla y_n
+\frac{p(p+1)}{2!}\nabla^2y_n\\
&+\frac{p(p+1)(p+2)}{3!}\nabla^3y_n+\cdots
\end{aligned}
}
$$

### Meaning of the symbols

- \(x\): the required input.
- \(x_n\): the last tabulated input.
- \(h\): common spacing.
- \(p\): normalized distance measured from the last input.
- \(y_n\): last function value.
- \(\nabla y_n,\nabla^2y_n,\ldots\): last entries of the backward-difference rows.

## 4. Worked example

Use the table below to estimate \(f(2.5)\).

| \(x\) | \(y\) |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 5 |
| 3 | 10 |

### Step 1: Construct the backward-difference table

The first differences are \(1,3,5\), and the second differences are \(2,2\).

| \(x\) | \(y\) | \(\nabla y\) | \(\nabla^2y\) |
|---:|---:|---:|---:|
| 0 | 1 | | |
| 1 | 2 | 1 | |
| 2 | 5 | 3 | 2 |
| 3 | 10 | 5 | 2 |

### Step 2: Calculate \(p\)

Here \(x_n=3\), \(h=1\), and \(x=2.5\).

$$
p=\frac{2.5-3}{1}=-0.5.
$$

### Step 3: Apply the backward formula

$$
\begin{aligned}
f(2.5)
&=y_n+p\nabla y_n
+\frac{p(p+1)}{2}\nabla^2y_n\\
&=10+(-0.5)(5)
+\frac{(-0.5)(0.5)}{2}(2)\\
&=10-2.5-0.25.
\end{aligned}
$$

Therefore,

$$
\boxed{f(2.5)=7.25.}
$$

## 5. Forward versus backward interpolation

| Feature | Newton forward | Newton backward |
|---|---|---|
| Best location | Near beginning | Near end |
| Reference input | \(x_0\) | \(x_n\) |
| Parameter | \(u=(x-x_0)/h\) | \(p=(x-x_n)/h\) |
| Difference entries | First entries | Last entries |
| Product factors | \(u(u-1)(u-2)\cdots\) | \(p(p+1)(p+2)\cdots\) |

## 6. Common mistakes

1. Using the first input \(x_0\) instead of the last input \(x_n\).
2. Forgetting that \(p\) is often negative for a point just before \(x_n\).
3. Using the first entries of the difference rows.
4. Writing \(p(p-1)\) instead of \(p(p+1)\) in the second term.
5. Using equally spaced formulas on unequally spaced data.

## 7. Practice questions

1. Define the first backward difference.
2. Write the expression for \(p\).
3. Which entries of the backward-difference rows are used?
4. If \(x_n=5\), \(h=2\), and \(x=4\), calculate \(p\).
5. Which formula is usually preferred for a point close to the last tabulated input?

### Answer check

1. \(\nabla y_i=y_i-y_{i-1}\).
2. \(p=(x-x_n)/h\).
3. The last entries of the backward-difference rows.
4. \(p=(4-5)/2=-0.5\).
5. Newton's backward interpolation formula.

## 8. Quick revision

- Backward interpolation is convenient near the end of an equally spaced table.
- Calculate \(p=(x-x_n)/h\).
- Use \(y_n,\nabla y_n,\nabla^2y_n,\ldots\).
- The product factors are \(p\), \(p(p+1)\), \(p(p+1)(p+2)\), and so on.

**Next:** Lagrange interpolation, which works even when the input values are not equally spaced.
