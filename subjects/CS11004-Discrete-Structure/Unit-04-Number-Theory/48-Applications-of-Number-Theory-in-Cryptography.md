# Lesson 48 — Applications of Number Theory in Cryptography

## 1. What is cryptography?

Cryptography studies mathematical methods for protecting information. It helps provide confidentiality, integrity and authentication in digital communication.

Number theory contributes tools such as:
- prime numbers and factorisation;
- GCD and coprimality;
- modular arithmetic;
- modular inverses;
- modular exponentiation;
- Fermat's Little Theorem and related results.

This lesson introduces the mathematics behind a classic public-key example. It is for understanding the concepts, not for designing a real security system.

## 2. Symmetric and public-key ideas

In **symmetric-key cryptography**, the same secret key is used to encrypt and decrypt.

In **public-key cryptography**, a public key can be shared while a corresponding private key is kept secret. RSA is a well-known mathematical example.

## 3. The number-theory ingredients

For RSA's mathematical construction, two distinct primes $p$ and $q$ are selected and multiplied:

$$n=pq.$$

Euler's totient function $\\varphi(n)$ counts the positive integers up to $n$ that are coprime to $n$. When $p$ and $q$ are distinct primes:

$$\\varphi(n)=(p-1)(q-1).$$

A public exponent $e$ is chosen so that:

$$\\gcd(e,\\varphi(n))=1.$$

The modular inverse of $e$ modulo $\\varphi(n)$ is an integer $d$ satisfying:

$$ed\\equiv1\\pmod{\\varphi(n)}.$$

The GCD and extended Euclidean algorithm explain why this inverse exists and how it can be found mathematically.

## 4. A tiny classroom illustration

Take the small primes $p=5$ and $q=11$.

Then:

$$n=pq=55$$

and

$$\\varphi(n)=(5-1)(11-1)=40.$$

The number 3 is coprime to 40, so it has an inverse modulo 40. Since

$$3\\times27=81\\equiv1\\pmod{40},$$

the inverse is 27.

This small example illustrates the role of modular inverses. These tiny values are deliberately unsuitable for protecting real information.

## 5. Why modular exponentiation appears

RSA's mathematical operations use powers reduced modulo $n$. Instead of calculating a huge ordinary integer and dividing at the end, we repeatedly reduce intermediate values modulo $n$.

The basic rule is:

$$ab\\bmod n=((a\\bmod n)(b\\bmod n))\\bmod n.$$

This keeps intermediate numbers smaller. Fast modular exponentiation computes $a^k\\bmod n$ efficiently using repeated squaring.

## 6. Where the earlier lessons connect

| Earlier topic | Role in the number-theory picture |
|---|---|
| Prime numbers | The construction uses prime factors |
| GCD | Tests whether two values are coprime |
| Extended Euclid | Finds modular inverses |
| Congruences | Describes equality of remainders |
| Fermat / Euler results | Help explain modular powers |
| Modular exponentiation | Makes large powers computationally manageable |

## 7. Important real-world caution

Real cryptographic systems require carefully chosen large parameters, secure implementations, padding, protocols and expert review. A classroom example is not secure merely because it uses primes or modular arithmetic. Do not use toy parameters or textbook code to protect real accounts or data.

## 8. Practice

1. What does $\\gcd(e,\\varphi(n))=1$ guarantee?
2. Find $\\varphi(n)$ when $p=3$ and $q=7$ are distinct primes.
3. Is 7 invertible modulo 20? Explain.
4. Find the inverse of 3 modulo 10.
5. Explain why modular arithmetic is useful when working with large powers.

### Answer check

1. It guarantees that the modular inverse of $e$ modulo $\\varphi(n)$ exists.
2. $(3-1)(7-1)=12$.
3. Yes, because $\\gcd(7,20)=1$.
4. 7, because $3\\cdot7=21\\equiv1\\pmod{10}$.
5. It allows reduction after each operation, keeping values manageable.

## 9. Exam-style questions

**2 marks:** Define public-key cryptography.

**3 marks:** Explain the role of GCD and modular inverse in the mathematical description of RSA.

**5 marks:** Describe how prime numbers, Euler's totient, congruences and modular inverses connect in a public-key cryptographic construction.

## Quick revision

- Cryptography uses mathematics to protect information.
- RSA is a classic public-key construction.
- Coprimality ensures the required modular inverse exists.
- Extended Euclid can find that inverse.
- Modular exponentiation makes large-power calculations efficient.
- Tiny classroom parameters are not secure.
