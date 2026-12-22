# Lesson 35 — Generating Functions

## 1. Definition and intuition

A generating function stores a sequence as a power series. For $a_0,a_1,a_2,\ldots$, its ordinary generating function (OGF) is

$$A(x)=\sum_{n=0}^{\infty}a_nx^n=a_0+a_1x+a_2x^2+\cdots.$$

The coefficient of $x^n$ is $a_n$. The exponent records the position of the term. We start at $a_0$ in this lesson; always check the indexing convention in a question.

## 2. Standard examples

For the constant sequence $1,1,1,\ldots$:

$$A(x)=1+x+x^2+\cdots=\frac{1}{1-x}.$$

For $0,0,5,0,\ldots$, the only non-zero term is $a_2=5$, so $A(x)=5x^2$.

For $1,2,3,4,\ldots$, we have $a_n=n+1$:

$$A(x)=1+2x+3x^2+\cdots=\frac{1}{(1-x)^2}.$$

For the geometric sequence $1,r,r^2,\ldots$:

$$A(x)=\frac{1}{1-rx}.$$

## 3. Operations

If $A(x)=\sum a_nx^n$ and $B(x)=\sum b_nx^n$, addition adds corresponding coefficients.

Multiplication uses convolution:

$$A(x)B(x)=\sum_{n=0}^{\infty}c_nx^n,\qquad
c_n=\sum_{k=0}^{n}a_kb_{n-k}.$$

The coefficient of $x^n$ is obtained by pairing terms whose exponents add to $n$. For example, $(1+x)(1+x+x^2+\cdots)$ has coefficients $1,2,2,2,\ldots$.

## 4. Worked examples

The OGF of $2,2,2,\ldots$ is

$$2+2x+2x^2+\cdots=\frac{2}{1-x}.$$

The OGF of $0,0,1,0,\ldots$ is $x^2$.

A useful general identity, for positive integer $k$, is

$$\frac{1}{(1-x)^k}=\sum_{n=0}^{\infty}\binom{n+k-1}{k-1}x^n.$$

## 5. Common mistakes

- Confusing the coefficient of $x^n$ with the $(n+1)$th term.
- Forgetting to state where the sequence starts.
- Multiplying coefficients term by term instead of using convolution.
- Not checking the first few coefficients.

## 6. Quick revision

- OGF: $A(x)=\sum_{n\geq0}a_nx^n$.
- Coefficient of $x^n$: $a_n$.
- $1,1,1,\ldots$ corresponds to $1/(1-x)$.
- $1,2,3,\ldots$ corresponds to $1/(1-x)^2$.

## 7. Practice

1. Find the OGF of $3,3,3,\ldots$.
2. Find the OGF of $0,0,4,0,\ldots$.
3. Expand $1/(1-2x)$ through $x^3$.
4. Find the first three coefficients of $(1+x)(1+x+x^2+\cdots)$.

### Answers

1. $3/(1-x)$.
2. $4x^2$.
3. $1+2x+4x^2+8x^3+\cdots$.
4. $1,2,2$.

## 8. Exam questions

1. Define an ordinary generating function.
2. Find the OGF of $a_n=n+1$.
3. Explain the convolution rule.
4. Find the first five terms represented by $1/(1-3x)$.

**Checkpoint:** Convert a sequence into a power series and identify its coefficients.