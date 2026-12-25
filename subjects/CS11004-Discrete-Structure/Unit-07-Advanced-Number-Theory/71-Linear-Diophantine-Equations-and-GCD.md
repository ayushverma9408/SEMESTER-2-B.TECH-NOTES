# Lesson 71 — Linear Diophantine Equations and GCD

## 1. What is a Diophantine equation?

A Diophantine equation asks for integer solutions. A common form is
\[
ax+by=c,
\]
where \(a,b,c\) are known integers and \(x,y\) are unknown integers.

## 2. Existence condition

The equation \(ax+by=c\) has an integer solution if and only if
\[
\gcd(a,b)\mid c.
\]

The extended Euclidean algorithm finds one solution when it exists. All solutions can then be described using a parameter.

## 3. Worked example

Solve
\[
15x+21y=6.
\]

The gcd is 3, and 3 divides 6, so solutions exist. Divide by 3:
\[
5x+7y=2.
\]
One solution is \(x=-1,y=1\), since \(-5+7=2\).

For \(ax+by=c\), if \((x_0,y_0)\) is one solution and \(d=\gcd(a,b)\), all integer solutions are
\[
x=x_0+\frac{b}{d}t,\qquad y=y_0-\frac{a}{d}t,\quad t\in\mathbb Z.
\]
Thus here
\[
\boxed{x=-1+7t,\quad y=1-5t}.
\]
Substitution gives \(15(-1+7t)+21(1-5t)=6\).

## 4. No-solution example

The equation \(12x+18y=5\) has no integer solution because \(\gcd(12,18)=6\), and 6 does not divide 5.

## 5. Connection with modular arithmetic

The equation \(ax\equiv c\pmod m\) is equivalent to asking whether there is an integer \(y\) such that
\[
ax-my=c.
\]
Therefore the congruence is solvable exactly when \(\gcd(a,m)\mid c\), the same gcd condition.

## 6. Practice

1. Does \(8x+12y=20\) have integer solutions?
2. Find one solution of \(6x+9y=3\).
3. Does \(10x+15y=7\) have an integer solution?
4. Write the general solution of \(4x+6y=2\), given one solution \((x_0,y_0)=(2,-1)\).

### Answers

1. Yes, because \(\gcd(8,12)=4\) divides 20. For example, \(x=1,y=1\).
2. \(x=-1,y=1\) gives \(-6+9=3\).
3. No, because 5 does not divide 7.
4. Here \(d=2\), so \(x=2+3t,\ y=-1-2t\), \(t\in\mathbb Z\).

## Common mistakes

- Confusing integer solutions with real-number solutions.
- Forgetting the gcd divisibility condition.
- Giving one solution when the question asks for all solutions.
- Using the wrong signs in the parameterised general solution.