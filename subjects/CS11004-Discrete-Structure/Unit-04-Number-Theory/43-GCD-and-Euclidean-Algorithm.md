# Lesson 43 — GCD and Euclidean Algorithm

## 1. Greatest common divisor

A **common divisor** of two integers divides both. The greatest common divisor (GCD), written $\gcd(a,b)$, is the greatest positive integer that divides both, provided they are not both zero.

Example: Common positive divisors of 18 and 30 are 1, 2, 3 and 6. Hence $\gcd(18,30)=6$.

## 2. Basic properties

For integers $a,b$ not both zero:

- $\gcd(a,b)=\gcd(|a|,|b|)$.
- $\gcd(a,0)=|a|$ when $a\neq0$.
- $\gcd(a,b)=\gcd(b,a)$.
- If $d$ divides both $a$ and $b$, then $d$ divides every integer linear combination $ma+nb$.

Two integers are **coprime** if their GCD is 1. For example, $\gcd(8,15)=1$.

## 3. Euclidean algorithm: the key idea

If $a=bq+r$ and $0\leq r<b$, then

$$\gcd(a,b)=\gcd(b,r).$$

A number divides both $a$ and $b$ exactly when it divides both $b$ and $a-bq=r$. Thus the common divisors do not change.

## 4. Worked example: Find $\gcd(252,105)$

$$252=105(2)+42$$
$$105=42(2)+21$$
$$42=21(2)+0$$

The last non-zero remainder is 21. Therefore,

$$\boxed{\gcd(252,105)=21}.$$

## 5. Another example

$$84=30(2)+24$$
$$30=24(1)+6$$
$$24=6(4)+0$$

Hence $\gcd(84,30)=6$.

## 6. Why the algorithm terminates

At every step, the new remainder is a non-negative integer smaller than the previous divisor. The remainders decrease until one becomes zero. The last non-zero remainder is the GCD.

## 7. C++ implementation

    #include <bits/stdc++.h>
    using namespace std;

    int gcdValue(int a, int b) {
        while (b != 0) {
            int r = a % b;
            a = b;
            b = r;
        }
        return abs(a);
    }

    int main() {
        int a, b;
        cin >> a >> b;
        cout << gcdValue(a, b) << '\n';
        return 0;
    }

For non-negative inputs, this is the standard iterative Euclidean algorithm. The C++ standard library also provides std::gcd in the numeric header.

## 8. Time complexity

The Euclidean algorithm takes $O(\log(\min(a,b)))$ remainder steps for positive inputs. It is much faster than checking every possible divisor one by one for large integers.

## 9. Common mistakes

- Returning the last quotient instead of the last non-zero remainder.
- Stopping before using the final non-zero remainder.
- Forgetting to handle negative inputs in code.
- Calling two numbers coprime merely because they are both prime; coprimality only requires GCD 1.
- Assuming $\gcd(0,0)$ has a usual positive GCD value; it is undefined under the standard definition used here.

## 10. Quick revision

- GCD = greatest positive common divisor.
- Coprime means GCD = 1.
- If $a=bq+r$, then $\gcd(a,b)=\gcd(b,r)$.
- Repeatedly divide; the last non-zero remainder is the GCD.
- The algorithm terminates because remainders strictly decrease.

## 11. Practice

1. Find $\gcd(48,18)$.
2. Find $\gcd(91,35)$.
3. Are 16 and 27 coprime?
4. Find $\gcd(0,23)$.
5. State why the Euclidean algorithm terminates.

### Answer check

1. $48=18(2)+12$, $18=12+6$, $12=6(2)$; answer 6.
2. $91=35(2)+21$, $35=21+14$, $21=14+7$, $14=7(2)$; answer 7.
3. Yes, GCD is 1.
4. 23.
5. Each non-zero remainder is smaller than the preceding divisor.

## 12. Exam-style questions

1. State and prove $\gcd(a,b)=\gcd(b,a-bq)$.
2. Use the Euclidean algorithm to find $\gcd(414,662)$.
3. Define coprime integers and give an example.
4. Write an algorithm or C++ program to calculate the GCD.

**Checkpoint:** Show every division step and identify the last non-zero remainder.