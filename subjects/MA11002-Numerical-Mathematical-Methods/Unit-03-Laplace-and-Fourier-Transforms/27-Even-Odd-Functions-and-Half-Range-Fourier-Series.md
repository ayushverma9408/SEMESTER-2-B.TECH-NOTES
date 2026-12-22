# Lesson 27 — Even/Odd Functions and Half-Range Fourier Series

## 1. Why symmetry matters

Fourier coefficients are integrals. Symmetry can turn an integral over \((-L,L)\) into a simpler integral over \((0,L)\), or make a coefficient zero immediately.

### Even function

A function is even if

$$
f(-x)=f(x).
$$

Its graph is symmetric about the vertical axis.

Examples: \(x^2\), \(\cos x\), and \(|x|\).

For an even function,

$$
\int_{-L}^{L}f(x)\,dx=2\int_0^L f(x)\,dx.
$$

### Odd function

A function is odd if

$$
f(-x)=-f(x).
$$

Its graph has rotational symmetry about the origin.

Examples: \(x\), \(x^3\), and \(\sin x\).

For an odd function,

$$
\int_{-L}^{L}f(x)\,dx=0.
$$

## 2. Symmetry of products

Remember these rules:

| Product | Symmetry |
|---|---|
| even × even | even |
| odd × odd | even |
| even × odd | odd |

Cosine is even and sine is odd.

Therefore:

- If \(f(x)\) is even, \(f(x)\sin(n\pi x/L)\) is odd, so \(b_n=0\).
- If \(f(x)\) is odd, \(f(x)\cos(n\pi x/L)\) is odd, so \(a_n=0\), and also \(a_0=0\).

## 3. Fourier series of an even function

For an even function on \((-L,L)\),

$$
b_n=0.
$$

The coefficients reduce to

$$
a_0=\frac{2}{L}\int_0^L f(x)\,dx,
$$

$$
a_n=\frac{2}{L}\int_0^L
f(x)\cos\left(\frac{n\pi x}{L}\right)dx.
$$

The series contains cosine terms only:

$$
f(x)=\frac{a_0}{2}
+\sum_{n=1}^{\infty}
a_n\cos\left(\frac{n\pi x}{L}\right).
$$

## 4. Fourier series of an odd function

For an odd function,

$$
a_0=0,\qquad a_n=0.
$$

The sine coefficients are

$$
b_n=\frac{2}{L}\int_0^L
f(x)\sin\left(\frac{n\pi x}{L}\right)dx.
$$

The series contains sine terms only:

$$
f(x)=\sum_{n=1}^{\infty}
b_n\sin\left(\frac{n\pi x}{L}\right).
$$

## 5. Half-range Fourier series

Sometimes a function is given only on \((0,L)\). We can still represent it using a Fourier series by extending it to \((-L,L)\).

There are two standard choices.

### A. Half-range cosine series

Extend the given function evenly:

$$
f(-x)=f(x).
$$

The resulting periodic extension is even, so only cosine terms appear:

$$
f(x)\sim\frac{a_0}{2}
+\sum_{n=1}^{\infty}a_n
\cos\left(\frac{n\pi x}{L}\right),
$$

where

$$
a_0=\frac{2}{L}\int_0^L f(x)\,dx,
$$

$$
a_n=\frac{2}{L}\int_0^L
f(x)\cos\left(\frac{n\pi x}{L}\right)dx.
$$

### B. Half-range sine series

Extend the given function oddly:

$$
f(-x)=-f(x).
$$

The resulting periodic extension is odd, so only sine terms appear:

$$
f(x)\sim\sum_{n=1}^{\infty}b_n
\sin\left(\frac{n\pi x}{L}\right),
$$

where

$$
b_n=\frac{2}{L}\int_0^L
f(x)\sin\left(\frac{n\pi x}{L}\right)dx.
$$

**Important:** The original function is only specified on \((0,L)\). The even or odd extension is a mathematical choice used to construct the corresponding series.

## 6. Worked example: half-range cosine series of \(f(x)=x\)

Find the half-range cosine series on \(0<x<L\).

Use

$$
a_0=\frac{2}{L}\int_0^L x\,dx=L.
$$

Thus the constant term is \(L/2\).

For \(n\geq1\),

$$
a_n=\frac{2}{L}\int_0^L
x\cos\left(\frac{n\pi x}{L}\right)dx.
$$

Integrating by parts gives

$$
a_n=\frac{2L}{n^2\pi^2}\left[(-1)^n-1\right].
$$

Therefore:

- if \(n\) is even, \(a_n=0\);
- if \(n\) is odd, \(a_n=-4L/(n^2\pi^2)\).

Hence

$$
\boxed{
x=\frac{L}{2}
-\frac{4L}{\pi^2}
\left[
\cos\left(\frac{\pi x}{L}\right)
+\frac{1}{3^2}\cos\left(\frac{3\pi x}{L}\right)
+\frac{1}{5^2}\cos\left(\frac{5\pi x}{L}\right)
+\cdots
\right]
}
$$

for \(0<x<L\).

## 7. Worked example: half-range sine series of \(f(x)=1\)

For \(0<x<L\),

$$
b_n=\frac{2}{L}\int_0^L
\sin\left(\frac{n\pi x}{L}\right)dx.
$$

Evaluating,

$$
b_n=\frac{2}{n\pi}\left[1-(-1)^n\right].
$$

So \(b_n=0\) for even \(n\), and \(b_n=4/(n\pi)\) for odd \(n\).

The half-range sine series is

$$
\boxed{
1=\frac{4}{\pi}
\left[
\sin\left(\frac{\pi x}{L}\right)
+\frac{1}{3}\sin\left(\frac{3\pi x}{L}\right)
+\frac{1}{5}\sin\left(\frac{5\pi x}{L}\right)
+\cdots
\right]
}
$$

for \(0<x<L\).

## 8. How to choose the correct half-range series

- If the question asks for a cosine series, use an even extension and calculate \(a_0,a_n\).
- If it asks for a sine series, use an odd extension and calculate \(b_n\).
- Do not calculate coefficients that symmetry tells you are zero.
- Use the interval \(0<x<L\) in the final statement.

## 9. Practice questions

1. Is \(x^4\) even or odd?
2. Is \(x^3\) even or odd?
3. Which coefficients vanish for an even function?
4. Which coefficients vanish for an odd function?
5. Write the formula for the half-range sine coefficient.
6. For the half-range sine series of \(f(x)=1\), which harmonics have nonzero coefficients?

### Answer check

1. Even.
2. Odd.
3. All \(b_n\).
4. \(a_0\) and all \(a_n\).
5. \(b_n=(2/L)\int_0^L f(x)\sin(n\pi x/L)\,dx\).
6. Odd harmonics only.

## 10. Quick revision

- Even function: cosine series only.
- Odd function: sine series only.
- Half-range cosine series uses an even extension.
- Half-range sine series uses an odd extension.
- Always check parity before doing integration.

**Next:** extend Fourier-series representation to non-periodic functions using the Fourier integral theorem.
