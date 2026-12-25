# Lesson 49 — Operational Amplifiers: Solved Numericals

## 1. Ideal op-amp assumptions in linear negative feedback

For an ideal op-amp operating in its linear region with negative feedback:

\[
I_+=I_-=0,\qquad V_+\approx V_-
\]

These are analysis rules, not universal properties in open-loop operation or saturation.

## 2. Inverting amplifier

\[
A_v=-\frac{R_f}{R_{in}}
\]

Example: \(R_f=100\ k\Omega\), \(R_{in}=10\ k\Omega\), \(V_{in}=0.2\ V\).

\[
A_v=-10,\qquad V_{out}=-2\ V
\]

The negative sign indicates phase inversion.

## 3. Non-inverting amplifier

\[
A_v=1+\frac{R_f}{R_1}
\]

For \(R_f=90\ k\Omega\), \(R_1=10\ k\Omega\), and \(V_{in}=0.3\ V\):

\[
A_v=10,\qquad V_{out}=3\ V
\]

This assumes supply rails allow the output to reach 3 V.

## 4. Summing amplifier

For an inverting summer:

\[
V_{out}=-R_f\left(\frac{V_1}{R_1}+\frac{V_2}{R_2}\right)
\]

Let \(R_f=10\ k\Omega\), \(R_1=10\ k\Omega\), \(R_2=20\ k\Omega\), \(V_1=1\ V\), \(V_2=2\ V\).

\[
V_{out}=-10k\left(\frac{1}{10k}+\frac{2}{20k}\right)=-2\ V
\]

## 5. Integrator and differentiator

Ideal inverting integrator:

\[
V_{out}=-\frac{1}{RC}\int V_{in}\,dt
\]

Ideal inverting differentiator:

\[
V_{out}=-RC\frac{dV_{in}}{dt}
\]

Practical circuits add components to control low- and high-frequency behaviour.

## 6. Practice

1. Inverting gain for \(R_f=40k\Omega\), \(R_{in}=10k\Omega\)? **Answer:** −4.
2. Non-inverting gain for \(R_f=30k\Omega\), \(R_1=10k\Omega\)? **Answer:** 4.
3. What is the ideal input current under linear negative feedback? **Answer:** Zero.
4. What is the output polarity of an inverting amplifier for positive input? **Answer:** Negative.
5. Which circuit produces output proportional to the time integral of input? **Answer:** Integrator.

## Exam checks

Use the correct topology formula. Confirm negative feedback and linear operation. Check output against supply rails before accepting an ideal calculated value.