# Lesson 110 — Transformer Equivalent Circuit and Motor Performance Masterclass

## Problem 1 — Ideal transformer currents

A 10 kVA, 1000 V / 200 V ideal transformer operates at rated apparent power.

\[
I_1=\frac{10\,000}{1000}=10\text{ A}
\]
\[
I_2=\frac{10\,000}{200}=50\text{ A}
\]

Voltage ratio \(=1000/200=5\); turns ratio \(N_1/N_2=5\). The ideal current ratio is inverse to the voltage ratio.

## Problem 2 — Efficiency

A transformer delivers 8 kW. Its iron loss is 100 W and copper loss at this operating point is 200 W.

\[
P_{in}=P_{out}+P_{iron}+P_{cu}
=8000+100+200=8300\text{ W}
\]

\[
\eta=\frac{P_{out}}{P_{in}}\times100
=\frac{8000}{8300}\times100
\approx96.39\%
\]

Do not add losses to output when calculating efficiency denominator without also identifying input power; here the input is output plus losses.

## Problem 3 — Induction motor speed

A 4-pole, 50 Hz induction motor runs at 1470 rpm.

\[
N_s=\frac{120f}{P}=\frac{120(50)}4=1500\text{ rpm}
\]
\[
s=\frac{1500-1470}{1500}=0.02=2\%
\]
\[
f_r=sf=0.02(50)=1\text{ Hz}
\]

## Concept checks

- Iron/core loss is approximately constant at fixed voltage and frequency.
- Copper loss varies approximately as current squared.
- Transformer kVA rating is not the same as kW output unless power factor is unity.
- Induction-motor rotor frequency is \(sf\), not always equal to supply frequency.

## Practice

A transformer delivers 4 kW with total losses of 250 W. Find efficiency.

\[
\eta=\frac{4000}{4000+250}\times100\approx94.12\%
\]

**Answer:** approximately 94.12%.