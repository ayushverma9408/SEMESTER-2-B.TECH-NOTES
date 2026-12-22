# Lesson 51 — Unit IV Formula Sheet

Use this as a last-minute revision sheet. Symbols are defined beside the formulas.

## 1. Finite differences

For equally spaced values with interval \(h\):

$$
\Delta y_i=y_{i+1}-y_i
$$

$$
\nabla y_i=y_i-y_{i-1}
$$

$$
\Delta^2y_i=\Delta y_{i+1}-\Delta y_i
$$

## 2. Newton forward interpolation

For a point near the beginning of an equally spaced table:

$$
u=\frac{x-x_0}{h}
$$

$$
y=y_0+u\Delta y_0+
\frac{u(u-1)}{2!}\Delta^2y_0+
\frac{u(u-1)(u-2)}{3!}\Delta^3y_0+\cdots
$$

## 3. Newton backward interpolation

For a point near the end of an equally spaced table:

$$
u=\frac{x-x_n}{h}
$$

$$
y=y_n+u\nabla y_n+
\frac{u(u+1)}{2!}\nabla^2y_n+
\frac{u(u+1)(u+2)}{3!}\nabla^3y_n+\cdots
$$

## 4. Lagrange interpolation

For distinct points \((x_i,y_i)\):

$$
P(x)=\sum_{i=0}^{n}y_i
\prod_{\substack{j=0\\j\ne i}}^{n}
\frac{x-x_j}{x_i-x_j}
$$

## 5. Fixed-point iteration

Rewrite \(f(x)=0\) as \(x=g(x)\):

$$
x_{n+1}=g(x_n)
$$

Local sufficient convergence condition:

$$
|g'(x)|<1
$$

near the fixed point.

## 6. Bisection

Midpoint:

$$
m_n=\frac{a_n+b_n}{2}
$$

After \(n\) iterations, interval width:

$$
b_n-a_n=\frac{b_0-a_0}{2^n}
$$

Midpoint error bound:

$$
|m_n-r|\leq\frac{b_0-a_0}{2^{n+1}}
$$

Here \(r\) is the root in the bracket.

## 7. Secant method

$$
x_{n+1}=x_n-
f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}
$$

## 8. Newton–Raphson method

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}
$$

## 9. Jacobi iteration

For \(Ax=b\), isolate each variable and calculate all new values from the previous iteration:

$$
x_i^{(k+1)}=
\frac{1}{a_{ii}}
\left(b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}\right)
$$

## 10. Gauss–Seidel iteration

Use already updated values in the current iteration:

$$
x_i^{(k+1)}=
\frac{1}{a_{ii}}
\left(
b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}
-\sum_{j>i}a_{ij}x_j^{(k)}
\right)
$$

## 11. Picard iteration

For \(y'=f(x,y)\), \(y(x_0)=y_0\):

$$
y_{n+1}(x)=y_0+\int_{x_0}^{x}f(t,y_n(t))\,dt
$$

Initial approximation:

$$
y_0(x)=y_0
$$

## 12. Taylor series method

$$
y(x_0+h)=y_0+hy'_0+
\frac{h^2}{2!}y''_0+
\frac{h^3}{3!}y'''_0+
\frac{h^4}{4!}y''''_0+\cdots
$$

For \(y'=f(x,y)\):

$$
y''=f_x+f_y\,y'
$$

## 13. Fourth-order Runge–Kutta

$$
k_1=hf(x_n,y_n)
$$

$$
k_2=hf(x_n+h/2,y_n+k_1/2)
$$

$$
k_3=hf(x_n+h/2,y_n+k_2/2)
$$

$$
k_4=hf(x_n+h,y_n+k_3)
$$

$$
y_{n+1}=y_n+\frac{k_1+2k_2+2k_3+k_4}{6}
$$

$$
x_{n+1}=x_n+h
$$

**Convention:** This sheet defines each \(k_i\) with the factor \(h\) included.

## 14. Symbol key

| Symbol | Meaning |
|---|---|
| \(h\) | Common data spacing or numerical step size, depending on the method |
| \(x_0,y_0\) | Initial or starting values |
| \(x_n,y_n\) | Values at iteration or step \(n\) |
| \(\Delta\) | Forward difference operator |
| \(\nabla\) | Backward difference operator |
| \(f'(x)\) | Ordinary derivative |
| \(f_x,f_y\) | Partial derivatives |
| \(\varepsilon\) | Chosen error tolerance |
| \(k_1,k_2,k_3,k_4\) | Four RK4 increments |

**Exam reminder:** Write the formula first, define the symbols, substitute values carefully, and retain enough decimal places until the final answer.
