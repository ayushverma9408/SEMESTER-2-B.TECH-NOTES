# Lesson 42 — Prime Numbers and Factorisation

## 1. What is a prime number?

A **prime number** is an integer greater than 1 whose only positive divisors are 1 and itself.

Examples: $2,3,5,7,11,13,17,\ldots$

A **composite number** is an integer greater than 1 that has a positive divisor other than 1 and itself.

Examples: $4,6,8,9,10,12,\ldots$

Important points:
- 1 is neither prime nor composite.
- 2 is the only even prime.
- 0 and negative integers are not prime numbers under this definition.

## 2. Prime divisors

A prime $p$ is a prime divisor of $n$ if $p\mid n$.

Example: The prime divisors of 30 are 2, 3 and 5 because

$$30=2\times3\times5.$$

## 3. Fundamental Theorem of Arithmetic

Every integer greater than 1 can be expressed as a product of primes, and this factorisation is unique apart from the order of the factors.

For example,

$$84=2\times2\times3\times7=2^2\cdot3\cdot7.$$

The prime factorisation is unique; rearranging the factors does not create a different factorisation.

## 4. How to test whether a number is prime

To test an integer $n>1$, it is enough to check possible prime divisors not exceeding $\sqrt n$.

Why? If $n=ab$ is composite, at least one of $a,b$ must be at most $\sqrt n$. Otherwise their product would exceed $n$.

### Worked example: Is 97 prime?

$$\sqrt{97}\approx9.85.$$

Check prime divisors up to 9: 2, 3, 5 and 7.

- 97 is not even.
- Its digit sum is 16, so it is not divisible by 3.
- It does not end in 0 or 5.
- $97=7(13)+6$, so it is not divisible by 7.

No prime at most $\sqrt{97}$ divides it. Therefore, 97 is prime.

## 5. Sieve of Eratosthenes

The Sieve of Eratosthenes finds all primes up to a chosen limit $N$.

1. List integers from 2 to $N$.
2. Start with 2; mark its multiples greater than itself as composite.
3. Move to the next unmarked number and mark its multiples.
4. Continue while the current number is at most $\sqrt N$.
5. All unmarked numbers are prime.

For efficiency, when processing prime $p$, marking can begin at $p^2$, because smaller multiples have already been marked by smaller prime factors.

## 6. Prime factorisation by repeated division

Example: Factorise 360.

$$360=2\times180
=2^2\times90
=2^3\times45
=2^3\times3^2\times5.$$

Therefore,

$$\boxed{360=2^3\cdot3^2\cdot5}.$$

## 7. Why primes matter

Prime numbers are the building blocks of positive integers. They are used in:
- simplifying fractions and finding GCD/LCM;
- divisibility and modular arithmetic;
- algorithms for factorisation and primality testing;
- number-theoretic cryptography.

Cryptography applications are introduced later in this unit.

## 8. Common mistakes

- Calling 1 a prime.
- Checking every integer up to $n$ instead of only primes up to $\sqrt n$.
- Forgetting that 2 is prime.
- Treating a composite number's factorisation as unique in every order; uniqueness is apart from order.
- Marking a prime itself as composite in the sieve.

## 9. Quick revision

- Prime: integer greater than 1 with exactly two positive divisors.
- Composite: integer greater than 1 with more than two positive divisors.
- 1 is neither.
- Every integer greater than 1 has a unique prime factorisation, apart from order.
- To test $n$, check prime divisors up to $\sqrt n$.

## 10. Practice

1. Is 1 prime, composite or neither?
2. Is 2 prime?
3. Find the prime factorisation of 126.
4. What is the largest prime divisor that needs checking to test 101?
5. Is 91 prime?

### Answer check

1. Neither.
2. Yes.
3. $126=2\cdot3^2\cdot7$.
4. $\sqrt{101}\approx10.05$, so check 2, 3, 5 and 7.
5. No; $91=7\cdot13$.

## 11. Exam-style questions

1. State the Fundamental Theorem of Arithmetic.
2. Explain why testing divisors only up to $\sqrt n$ is sufficient.
3. Use the Sieve of Eratosthenes to find all primes up to 30.
4. Find the prime factorisation of 756.

**Checkpoint:** For primality, explain why the square-root limit is enough, not just the list of divisors you tested.