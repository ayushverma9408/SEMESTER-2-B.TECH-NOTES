# Lesson 29 — Binomial Coefficients and Identities

> **Unit III: Elementary Combinatorics**  
> **Goal:** Expand powers of a two-term expression and use coefficient identities.

## 1. Binomial theorem

A binomial has two terms, such as $a+b$. For a non-negative integer $n$:

$$(a+b)^n=\sum_{r=0}^{n}C(n,r)a^{n-r}b^r$$

Here $C(n,r)$ is the number of ways to select $r$ objects from $n$ distinct objects.

## 2. Small expansions

$$(a+b)^2=a^2+2ab+b^2$$

$$(a+b)^3=a^3+3a^2b+3ab^2+b^3$$

$$(a+b)^4=a^4+4a^3b+6a^2b^2+4ab^3+b^4$$

The coefficients form rows of Pascal's triangle:

$$1$$
$$1\quad1$$
$$1\quad2\quad1$$
$$1\quad3\quad3\quad1$$
$$1\quad4\quad6\quad4\quad1$$

## 3. General term

The term with index $r$ is term number $r+1$:

$$T_{r+1}=C(n,r)a^{n-r}b^r$$

Example: Fourth term of $(x+2)^6$. Since the term number is 4, set $r+1=4$, so $r=3$:

$$T_4=C(6,3)x^3(2^3)=20\times8x^3=160x^3$$

## 4. Pascal identity

$$C(n,r)=C(n-1,r-1)+C(n-1,r)$$

Counting explanation: Fix one object. Either it is included (choose the remaining $r-1$ from $n-1$) or excluded (choose all $r$ from $n-1$). Add these disjoint cases.

## 5. Important identities

**Sum of coefficients:** Put $a=b=1$ in the theorem.

$$\sum_{r=0}^{n}C(n,r)=2^n$$

**Alternating sum:** Put $a=1,b=-1$.

$$\sum_{r=0}^{n}(-1)^rC(n,r)=0,\qquad n\geq1$$

**Symmetry:**

$$C(n,r)=C(n,n-r)$$

**Sum of squares:**

$$\sum_{r=0}^{n}C(n,r)^2=C(2n,n)$$

## 6. Worked examples

**Expand $(x+3)^3$:**

$$x^3+3x^2(3)+3x(9)+27=x^3+9x^2+27x+27$$

**Coefficient of $x^4$ in $(2x+1)^6$:**

The general term is $C(6,r)(2x)^{6-r}$. Set $6-r=4$, so $r=2$.

$$\text{Coefficient}=C(6,2)2^4=15\times16=240$$

**Sum of coefficients in $(x+1)^7$:**

Put $x=1$: $(1+1)^7=128$.

## 7. Common mistakes

- Starting the summation at $r=1$ instead of $r=0$.
- Confusing term number $r+1$ with index $r$.
- Forgetting to raise the coefficient and variable to the correct powers.
- Reporting a full term when the question asks only for its coefficient.

## 8. Practice

1. Expand $(x+2)^2$.
2. Expand $(a+b)^4$.
3. Find the third term of $(x+1)^5$.
4. Find the coefficient of $x^3$ in $(2x+1)^5$.
5. Evaluate $C(8,3)$.
6. Find the sum of coefficients in $(x+1)^7$.
7. State Pascal's identity.
8. Evaluate $\sum_{r=0}^{4}C(4,r)$.
9. State the symmetry identity.
10. Explain the counting meaning of $C(n,r)$.

<details>
<summary><strong>Answer check</strong></summary>

1. $x^2+4x+4$. 2. $a^4+4a^3b+6a^2b^2+4ab^3+b^4$. 3. $10x^3$. 4. 80. 5. 56. 6. 128. 7. Pascal identity above. 8. 16. 9. $C(n,r)=C(n,n-r)$. 10. Ways to choose $r$ objects from $n$ distinct objects.

</details>

## 9. Exam practice

**2 marks:** State the binomial theorem and Pascal's identity.  
**3–4 marks:** Expand a binomial or find a specified term or coefficient.  
**5 marks:** Prove a binomial identity using a combinatorial argument or substitution.

**Next:** Generalized Permutations and Combinations.