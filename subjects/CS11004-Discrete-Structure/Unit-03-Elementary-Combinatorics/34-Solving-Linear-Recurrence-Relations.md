# Lesson 34 — Solving Linear Recurrence Relations

> **Unit III: Elementary Combinatorics**  
> **Goal:** Find an explicit formula for a linear recurrence with constant coefficients.

## 1. Why solve a recurrence?

A recurrence gives terms using earlier terms. An explicit formula gives the $n$th term directly.

For example, $a_n=2a_{n-1}$ with $a_0=3$ gives $3,6,12,24,\ldots$. Its explicit form is $a_n=3\cdot2^n$.

This lesson introduces the characteristic-root method for second-order homogeneous linear recurrences with constant coefficients.

## 2. Standard form

Consider:

$$a_n=pa_{n-1}+qa_{n-2}$$

where $p$ and $q$ are constants. Assume a trial solution:

$$a_n=r^n$$

Substituting gives:

$$r^n=pr^{n-1}+qr^{n-2}$$

Divide by $r^{n-2}$:

$$r^2-pr-q=0$$

This is the **characteristic equation**.

## 3. Two distinct real roots

If the characteristic equation has distinct roots $r_1$ and $r_2$, the general solution is:

$$a_n=A r_1^n+B r_2^n$$

Use the initial conditions to calculate constants $A$ and $B$.

### Worked example

Solve:

$$a_n=5a_{n-1}-6a_{n-2},\quad a_0=2,\quad a_1=5$$

**Step 1: Characteristic equation**

$$r^2-5r+6=0$$

Factor:

$$(r-2)(r-3)=0$$

Roots are $r_1=2$ and $r_2=3$.

**Step 2: General solution**

$$a_n=A2^n+B3^n$$

**Step 3: Apply initial conditions**

For $n=0$:

$$A+B=2$$

For $n=1$:

$$2A+3B=5$$

Subtract twice the first equation from the second: $B=1$. Then $A=1$.

Therefore:

$$\boxed{a_n=2^n+3^n}$$

Check: $a_0=1+1=2$ and $a_1=2+3=5$.

## 4. Repeated root

If the characteristic equation has a repeated root $r$, the solution is:

$$a_n=(A+Bn)r^n$$

Example: $a_n=4a_{n-1}-4a_{n-2}$ has characteristic equation:

$$r^2-4r+4=(r-2)^2=0$$

So its general solution is:

$$a_n=(A+Bn)2^n$$

Initial values determine $A$ and $B$.

## 5. Complex roots

If the characteristic roots are complex, the real-valued sequence can be expressed using sine and cosine terms. This course's basic characteristic method can first be practised with real roots; do not treat a complex pair as two unrelated real roots.

## 6. Fibonacci example

The Fibonacci recurrence is:

$$F_n=F_{n-1}+F_{n-2}$$

Its characteristic equation is:

$$r^2-r-1=0$$

The roots are:

$$r_1=\frac{1+\sqrt5}{2},\qquad r_2=\frac{1-\sqrt5}{2}$$

Using $F_0=0$ and $F_1=1$ gives Binet's formula:

$$F_n=\frac{1}{\sqrt5}\left[\left(\frac{1+\sqrt5}{2}\right)^n-\left(\frac{1-\sqrt5}{2}\right)^n\right]$$

The recurrence is usually easier for generating consecutive Fibonacci terms; the explicit formula is useful for direct mathematical analysis.

## 7. A reliable solving checklist

1. Rewrite the recurrence in standard form.
2. Form the characteristic equation.
3. Solve for its roots.
4. Choose the correct general-solution form (distinct or repeated roots).
5. Substitute initial conditions.
6. Check the first terms against the original recurrence.

## 8. Common mistakes

- Writing the wrong sign in the characteristic equation.
- Forgetting the $Bn$ factor for a repeated root.
- Not using all initial conditions.
- Giving the general solution without finding its constants.
- Failing to check the result in the original recurrence.

## 9. Practice

1. Form the characteristic equation for $a_n=3a_{n-1}+4a_{n-2}$.
2. Find the roots for $r^2-7r+12=0$.
3. State the general solution when roots are 2 and 5.
4. State the general solution for a repeated root 3.
5. Solve $a_n=3a_{n-1}-2a_{n-2}$ with $a_0=1,a_1=2$.
6. Why are two constants needed for a second-order recurrence?

<details>
<summary><strong>Answer check</strong></summary>

1. $r^2-3r-4=0$. 2. 3 and 4. 3. $a_n=A2^n+B5^n$. 4. $a_n=(A+Bn)3^n$. 5. Characteristic roots 1 and 2; $a_n=2^n$. 6. Two independent initial values are needed to determine the two constants.

</details>

## 10. Exam practice

**2 marks:** Define a characteristic equation.  
**3–4 marks:** Solve a recurrence with distinct real roots.  
**5 marks:** Solve a second-order recurrence with initial conditions and verify the explicit formula.

**Next:** Generating Functions.