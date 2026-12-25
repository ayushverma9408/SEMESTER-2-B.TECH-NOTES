# Lesson 72 — Number-Theory Applications and Cryptography Concepts

## 1. Why modular arithmetic appears in computing

Modular arithmetic models quantities that wrap around:
- clock arithmetic;
- cyclic counters;
- checksums and residue calculations;
- parts of public-key cryptography.

A clock with 12 positions naturally uses arithmetic modulo 12. For example, 9 hours after 8 o'clock gives \(8+9=17\equiv5\pmod{12}\).

## 2. A mathematical view of RSA

RSA is a public-key cryptosystem built from prime factorisation and modular arithmetic. At a high level:
1. Choose two distinct primes \(p,q\).
2. Compute \(n=pq\) and \(\varphi(n)=(p-1)(q-1)\).
3. Choose an exponent \(e\) coprime to \(\varphi(n)\).
4. Choose \(d\) such that \(ed\equiv1\pmod{\varphi(n)}\).
5. The public key uses \((n,e)\); the private key uses \(d\).

The important discrete-mathematics connection is the modular inverse: \(d\) is obtained using the extended Euclidean algorithm.

## 3. A tiny arithmetic illustration

Take \(p=5,q=11\). Then \(n=55\) and
\[
\varphi(n)=(5-1)(11-1)=40.
\]
Choose \(e=3\), which is coprime to 40. Its inverse modulo 40 is \(d=27\), because \(3\cdot27=81\equiv1\pmod{40}\).

This is only a classroom-sized illustration. Such tiny values are completely insecure and must never be used to protect real information.

## 4. Why the inverse relation matters

The congruence \(ed\equiv1\pmod{\varphi(n)}\) means that for some integer \(k\),
\[
ed=1+k\varphi(n).
\]
The correctness argument uses modular exponentiation and number-theoretic results such as Euler's theorem or Fermat's Little Theorem in the appropriate setting.

## 5. Other applications

- **Error detection:** a checksum can use a residue to detect certain changes.
- **Scheduling:** simultaneous repeating cycles can be modelled with congruences and CRT.
- **Computer arithmetic:** fixed-width counters wrap around after a modulus.
- **Hashing:** modular reduction can map large integer values into a fixed range (though a real hash design needs more than this observation).

## 6. Practice

1. A 12-hour clock shows 10. What does it show after 17 hours?
2. For \(p=3,q=7\), calculate \(n\) and \(\varphi(n)\).
3. Explain why \(e\) must have a modular inverse modulo \(\varphi(n)\).
4. Which algorithm can find the inverse \(d\)?

### Answers

1. \(10+17=27\equiv3\pmod{12}\), so 3.
2. \(n=21\), \(\varphi(n)=2\cdot6=12\).
3. The construction requires \(ed\equiv1\pmod{\varphi(n)}\); such an inverse exists exactly when the gcd is 1.
4. The extended Euclidean algorithm.

## Important scope note

This lesson explains the mathematical ideas only. Real cryptographic security depends on large parameters, correct implementations and additional safeguards; toy calculations are for learning, not real-world protection.