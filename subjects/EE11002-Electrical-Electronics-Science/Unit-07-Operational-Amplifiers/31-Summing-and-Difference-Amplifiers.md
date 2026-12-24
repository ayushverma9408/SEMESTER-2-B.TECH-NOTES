# Lesson 31 — Summing and Difference Op-Amp Amplifiers

## 1. Summing amplifier

A summing amplifier combines several input voltages. A common circuit is the inverting summing amplifier: each input connects to the inverting node through its own resistor, while the non-inverting terminal is grounded.

For an ideal op-amp with negative feedback, the inverting node is at virtual ground. KCL gives:

$$\frac{V_1}{R_1}+\frac{V_2}{R_2}+\cdots+\frac{V_n}{R_n}=\frac{-V_o}{R_f}$$

Therefore:

$$\boxed{V_o=-R_f\left(\frac{V_1}{R_1}+\frac{V_2}{R_2}+\cdots+\frac{V_n}{R_n}\right)}$$

If all input resistors equal $R$:

$$V_o=-\frac{R_f}{R}(V_1+V_2+\cdots+V_n)$$

If $R_f=R$, output is the negative sum of the inputs.

### Example

Let $R_1=R_2=R_f=10$ kΩ, $V_1=1$ V and $V_2=2$ V.

$$V_o=-(1+2)=-3\text{ V}$$

## 2. Difference amplifier

A difference amplifier produces an output proportional to the difference between two input signals.

For the standard four-resistor difference amplifier, if resistor ratios are matched:

$$\frac{R_2}{R_1}=\frac{R_4}{R_3}$$

then:

$$\boxed{V_o=\frac{R_2}{R_1}(V_2-V_1)}$$

Here $V_2$ is applied to the non-inverting-side divider and $V_1$ to the inverting input through its input resistor, following the standard circuit convention.

### Example

If the matched ratio is $R_2/R_1=5$, $V_2=1.2$ V and $V_1=0.8$ V:

$$V_o=5(1.2-0.8)=2\text{ V}$$

## 3. Why resistor matching matters

The difference amplifier should amplify the difference while rejecting a signal common to both inputs. Accurate resistor-ratio matching improves common-mode rejection. Real resistor tolerances affect performance.

## 4. Summing versus difference amplifier

| Summing amplifier | Difference amplifier |
|---|---|
| Combines multiple inputs | Subtracts one signal from another |
| Common form is inverting | Standard form can produce non-inverted difference |
| Useful in signal mixing and weighted addition | Useful in sensor interfaces and differential measurement |

## 5. Practice questions

1. Two inputs 0.5 V and 1.5 V are applied to an equal-resistor inverting summer with $R_f=R$. Find output. **Answer:** −2 V.
2. If $R_f/R_1=4$, find output for $V_2-V_1=0.25$ V in a matched difference amplifier. **Answer:** 1 V.
3. What is the purpose of resistor-ratio matching? **Answer:** To improve common-mode signal rejection.
4. What does a summing amplifier do? **Answer:** Produces a weighted sum of input signals.
5. What does a difference amplifier do? **Answer:** Produces an output proportional to the difference of two inputs.

**Quick revision:** Inverting summer: $V_o=-R_f\sum(V_i/R_i)$. Matched difference amplifier: $V_o=(R_2/R_1)(V_2-V_1)$ for the stated input convention.