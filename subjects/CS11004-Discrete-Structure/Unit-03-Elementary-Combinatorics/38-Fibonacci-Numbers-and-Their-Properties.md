# Lesson 38 — Fibonacci Numbers and Their Properties

## 1. Definition

The Fibonacci sequence is formed by adding the two previous terms. We use

$$F_0=0,\qquad F_1=1,$$

and, for $n\geq2$,

$$\boxed{F_n=F_{n-1}+F_{n-2}}.$$

Thus the sequence is

$$0,1,1,2,3,5,8,13,21,34,\ldots$$

Some books start with $F_1=1,F_2=1$. Always check the initial conditions.

## 2. Calculate terms

- $F_2=F_1+F_0=1$.
- $F_3=F_2+F_1=2$.
- $F_4=F_3+F_2=3$.
- $F_5=F_4+F_3=5$.
- $F_6=F_5+F_4=8$.

Each new term uses the two immediately preceding terms.

## 3. Solve using the characteristic equation

Rewrite the recurrence as

$$F_n-F_{n-1}-F_{n-2}=0.$$

Assume a solution of the form $F_n=r^n$. Substitution gives

$$r^2-r-1=0.$$

The roots are

$$\phi=\frac{1+\sqrt5}{2},\qquad
\psi=\frac{1-\sqrt5}{2}.$$

Therefore the general form is $F_n=A\phi^n+B\psi^n$. Applying $F_0=0$ and $F_1=1$ gives Binet's formula.

## 4. Binet's formula

$$\boxed{F_n=\frac{\phi^n-\psi^n}{\sqrt5}}.$$

This formula calculates the $n$th term directly. The result is an integer even though the expression contains irrational numbers.

**Example:** From the recurrence, $F_0,\ldots,F_6=0,1,1,2,3,5,8$, so $F_6=8$.

## 5. Useful identities

### Sum of terms

$$F_0+F_1+\cdots+F_n=F_{n+2}-1.$$

For $n=4$, the left side is $0+1+1+2+3=7$, and the right side is $F_6-1=8-1=7$.

### Sum of squares

$$F_0^2+F_1^2+\cdots+F_n^2=F_nF_{n+1}.$$

For $n=4$, the left side is $15$ and the right side is $3\times5=15$.

### Parity pattern

The parity repeats as odd, odd, even. Hence $F_n$ is even exactly when $n$ is divisible by 3.

## 6. Generating function

Define

$$F(x)=F_0+F_1x+F_2x^2+\cdots.$$

Using the recurrence and initial values gives

$$\boxed{F(x)=\frac{x}{1-x-x^2}}.$$

Its expansion begins

$$x+x^2+2x^3+3x^4+5x^5+\cdots,$$

whose coefficient of $x^n$ is $F_n$.

## 7. Iterative algorithm

Keep two consecutive terms, initially 0 and 1. Add them, then shift forward.

    #include <bits/stdc++.h>
    using namespace std;

    int main() {
        int n;
        cin >> n;
        long long a = 0, b = 1;

        if (n == 0) {
            cout << 0 << '\n';
            return 0;
        }

        for (int i = 2; i <= n; i++) {
            long long c = a + b;
            a = b;
            b = c;
        }

        cout << b << '\n';
        return 0;
    }

This takes $O(n)$ additions and $O(1)$ extra space. A fixed-width integer type has a limit, so very large terms require big-integer arithmetic.

## 8. Common mistakes

- Mixing different starting-index conventions.
- Adding the wrong two previous terms.
- Using a summation identity with the wrong upper index.
- Assuming every Fibonacci number is odd.
- Ignoring integer overflow for large indices.

## 9. Quick revision

- Initial values: $F_0=0,F_1=1$.
- Recurrence: $F_n=F_{n-1}+F_{n-2}$.
- Characteristic equation: $r^2-r-1=0$.
- Binet: $F_n=(\phi^n-\psi^n)/\sqrt5$.
- OGF: $F(x)=x/(1-x-x^2)$.
- Sum: $\sum_{i=0}^{n}F_i=F_{n+2}-1$.

## 10. Practice

1. Find $F_7$.
2. Find $F_0+F_1+\cdots+F_5$ using the sum identity.
3. Write the characteristic equation.
4. Which of $F_6,F_7,F_8,F_9$ are even?
5. State the OGF under this lesson's indexing convention.

### Answers

1. $F_7=13$.
2. $F_7-1=12$.
3. $r^2-r-1=0$.
4. $F_6=8$ and $F_9=34$.
5. $x/(1-x-x^2)$.

## 11. Exam questions

1. Define the Fibonacci sequence and calculate its first eight terms.
2. Solve the recurrence using characteristic roots.
3. State and verify the sum identity for a small value of $n$.
4. Obtain the generating function.
5. Explain why every third Fibonacci number is even.

**Checkpoint:** Keep the initial values visible whenever applying a Fibonacci formula.