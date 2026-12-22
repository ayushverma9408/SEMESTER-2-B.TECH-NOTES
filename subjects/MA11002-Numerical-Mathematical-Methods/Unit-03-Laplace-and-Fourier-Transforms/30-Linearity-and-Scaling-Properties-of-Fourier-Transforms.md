# Lesson 30 — Linearity and Scaling Properties of Fourier Transforms

## 1. The transform convention

Throughout this lesson,

$$
F(\omega)=\mathcal F\{f(x)\}
=\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx.
$$

The inverse is

$$
f(x)=\frac{1}{2\pi}
\int_{-\infty}^{\infty}F(\omega)e^{i\omega x}\,d\omega.
$$

We write \(\mathcal F\{f\}\) as a short form for the Fourier transform of \(f\).

## 2. Linearity property

If

$$
\mathcal F\{f(x)\}=F(\omega),
\qquad
\mathcal F\{g(x)\}=G(\omega),
$$

then for constants \(a\) and \(b\),

$$
\boxed{
\mathcal F\{af(x)+bg(x)\}
=aF(\omega)+bG(\omega).
}
$$

### Why?

Start from the definition:

$$
\mathcal F\{af+bg\}
=\int_{-\infty}^{\infty}
[af(x)+bg(x)]e^{-i\omega x}\,dx.
$$

Split the integral:

$$
=a\int_{-\infty}^{\infty}f(x)e^{-i\omega x}\,dx
+b\int_{-\infty}^{\infty}g(x)e^{-i\omega x}\,dx.
$$

Therefore,

$$
\mathcal F\{af+bg\}=aF+bG.
$$

The transform of a sum is the sum of the transforms.

## 3. Worked example using linearity

Suppose

$$
\mathcal F\{f(x)\}=F(\omega),
\qquad
\mathcal F\{g(x)\}=G(\omega).
$$

Find the transform of \(5f(x)-2g(x)\).

Directly applying linearity,

$$
\boxed{
\mathcal F\{5f(x)-2g(x)\}
=5F(\omega)-2G(\omega).
}
$$

No new integration is required.

## 4. Scaling property

If

$$
\mathcal F\{f(x)\}=F(\omega),
$$

then for a nonzero real number \(a\),

$$
\boxed{
\mathcal F\{f(ax)\}
=\frac{1}{|a|}F\left(\frac{\omega}{a}\right).
}
$$

The absolute value in the denominator is important, especially when \(a\) is negative.

### Derivation

Let

$$
H(\omega)=\int_{-\infty}^{\infty}
f(ax)e^{-i\omega x}\,dx.
$$

Set \(u=ax\). Then \(x=u/a\) and \(dx=du/a\). If \(a>0\), the limits remain in the same order, giving

$$
H(\omega)=\frac{1}{a}
\int_{-\infty}^{\infty}
f(u)e^{-i(\omega/a)u}\,du
=\frac{1}{a}F\left(\frac{\omega}{a}\right).
$$

If \(a<0\), the substitution reverses the integration limits; reversing them contributes another negative sign. The result is therefore

$$
H(\omega)=\frac{1}{|a|}F\left(\frac{\omega}{a}\right).
$$

## 5. Worked example: transform of a compressed function

Suppose

$$
\mathcal F\{f(x)\}=F(\omega).
$$

Find the transform of \(f(3x)\).

Use \(a=3\):

$$
\boxed{
\mathcal F\{f(3x)\}
=\frac{1}{3}F\left(\frac{\omega}{3}\right).
}
$$

The function is compressed in the original variable, and its transform is spread out in frequency.

## 6. Worked example: negative scaling

Find the transform of \(f(-2x)\).

Here \(a=-2\), so

$$
\boxed{
\mathcal F\{f(-2x)\}
=\frac{1}{2}F\left(-\frac{\omega}{2}\right).
}
$$

Notice that the denominator is \(2\), not \(-2\), because the scaling formula contains \(|a|\).

## 7. Useful consequences

### Amplitude multiplication

Multiplying a function by a constant multiplies its transform by the same constant:

$$
\mathcal F\{cf(x)\}=cF(\omega).
$$

### Reflection

Putting \(a=-1\) gives

$$
\mathcal F\{f(-x)\}=F(-\omega).
$$

Reflection in the original variable reflects the transform in frequency.

## 8. Common mistakes

1. Forgetting the factor \(1/|a|\).
2. Writing \(F(a\omega)\) instead of \(F(\omega/a)\).
3. Using \(a\) rather than \(|a|\) in the denominator.
4. Applying scaling to the transform variable when the changed expression is actually \(f(ax)\).

## 9. Practice questions

1. State the linearity property.
2. If \(\mathcal F\{f\}=F\), find \(\mathcal F\{7f\}\).
3. Find \(\mathcal F\{f(4x)\}\).
4. Find \(\mathcal F\{f(-3x)\}\).
5. Find \(\mathcal F\{f(-x)\}\).

### Answer check

1. \(\mathcal F\{af+bg\}=aF+bG\).
2. \(7F(\omega)\).
3. \((1/4)F(\omega/4)\).
4. \((1/3)F(-\omega/3)\).
5. \(F(-\omega)\).

## 10. Quick revision

- Linearity: transform distributes over sums and constants.
- Scaling: \(\mathcal F\{f(ax)\}=(1/|a|)F(\omega/a)\).
- Negative scaling reverses the frequency argument.
- Keep the absolute value in the denominator.

**Next:** study shifts in the original variable and shifts in frequency.
