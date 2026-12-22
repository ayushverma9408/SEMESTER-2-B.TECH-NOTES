# Lesson 44 — Extended Euclidean Algorithm and Bézout's Identity

## 1. From GCD to a linear combination

The Euclidean algorithm finds $\gcd(a,b)$. The **extended Euclidean algorithm** also finds integers $x,y$ such that

$$ax+by=\gcd(a,b).$$

This is Bézout's identity. The integers $x,y$ are called Bézout coefficients and need not be unique.

## 2. Worked example: Find coefficients for 252 and 105

From the Euclidean algorithm:

$$252=105(2)+42$$
$$105=42(2)+21$$
$$42=21(2)+0$$

The GCD is 21. Work backwards:

$$21=105-2(42).$$

Since $42=252-2(105)$,

$$21=105-2(252-2(105))$$
$$21=-2(252)+5(105).$$

Thus $x=-2,y=5$.

## 3. General back-substitution method

1. Use Euclid's algorithm to find the GCD.
2. Take the final non-zero remainder.
3. Rearrange the previous division equation to express that remainder.
4. Substitute earlier remainder expressions until only the original inputs remain.
5. Collect the coefficients of $a$ and $b$.

## 4. Another worked example

Find $x,y$ such that $84x+30y=6$.

$$84=30(2)+24$$
$$30=24(1)+6$$
$$24=6(4)+0.$$

Back-substitute:

$$6=30-24=30-(84-2(30))=-84+3(30).$$

Thus $x=-1,y=3$.

## 5. Linear Diophantine equations

Consider $ax+by=c$, where $a,b,c$ are integers and $a,b$ are not both zero.

An integer solution exists **if and only if**

$$\gcd(a,b)\mid c.$$

Necessity: every integer combination $ax+by$ is divisible by the GCD.

Sufficiency: Bézout's identity gives a combination equal to $d=\gcd(a,b)$. If $d\mid c$, multiply that combination by $c/d$.

Example: $18x+30y=7$ has no integer solution because $\gcd(18,30)=6$ and $6\nmid7$.

For $18x+30y=12$, solutions exist. Since

$$6=2(18)-30,$$

multiplying by 2 gives

$$12=4(18)-2(30).$$

One solution is $x=4,y=-2$.

## 6. Modular inverse connection

An integer $a$ has a multiplicative inverse modulo $n$ exactly when

$$\gcd(a,n)=1.$$

If extended Euclid gives $ax+ny=1$, then $ax\equiv1\pmod n$. Thus $x$ is an inverse of $a$ modulo $n$.

Example: Find the inverse of 3 modulo 7.

$$7=3(2)+1\quad\Rightarrow\quad1=7-2(3).$$

So $-2\equiv5\pmod7$, and the inverse is 5.

## 7. Common mistakes

- Stopping after finding the GCD without back-substitution.
- Losing a negative sign while rearranging an equation.
- Claiming a solution to $ax+by=c$ without checking the GCD condition.
- Assuming Bézout coefficients are unique.
- Claiming a modular inverse exists when the GCD is not 1.

## 8. Quick revision

- Bézout: $ax+by=\gcd(a,b)$ for some integers $x,y$.
- Extended Euclid finds both the GCD and coefficients.
- $ax+by=c$ has integer solutions exactly when $\gcd(a,b)\mid c$.
- $a^{-1}\pmod n$ exists exactly when $\gcd(a,n)=1$.

## 9. Practice

1. Express $\gcd(35,12)$ as a linear combination.
2. Find $x,y$ such that $56x+15y=1$.
3. Does $14x+21y=10$ have integer solutions?
4. Find the inverse of 4 modulo 9.
5. State Bézout's identity.

### Answer check

1. $35=12(2)+11$, $12=11+1$, so $1=3(12)-35$.
2. $56=15(3)+11$, $15=11+4$, $11=4(2)+3$, $4=3+1$. Back-substitution gives $1=4(56)-13(15)$.
3. No; GCD is 7 and $7\nmid10$.
4. 7, because $4(7)=28\equiv1\pmod9$.
5. For integers $a,b$ not both zero, some integers $x,y$ satisfy $ax+by=\gcd(a,b)$.

## 10. Exam-style questions

1. State Bézout's identity and demonstrate it using extended Euclid.
2. Solve or prove insoluble: $24x+36y=18$.
3. Find the inverse of 11 modulo 26, if it exists.
4. Prove the GCD condition for solvability of $ax+by=c$.

**Checkpoint:** For modular inverses, first check the GCD; then use Bézout coefficients.