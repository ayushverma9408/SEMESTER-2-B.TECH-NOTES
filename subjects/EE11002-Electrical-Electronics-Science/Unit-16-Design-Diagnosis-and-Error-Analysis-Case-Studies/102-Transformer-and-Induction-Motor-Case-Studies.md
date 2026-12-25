# Lesson 102 — Transformer and Induction Motor Case Studies

## 1. Transformer: rating and current

A transformer rated at 5 kVA, 200 V / 100 V is assumed ideal for this calculation.

The rated apparent power is the same on both sides:

\[
S=V_1I_1=V_2I_2=5000\text{ VA}
\]

Primary rated current:

\[
I_1=\frac{5000}{200}=25\text{ A}
\]

Secondary rated current:

\[
I_2=\frac{5000}{100}=50\text{ A}
\]

The turns/voltage ratio is:

\[
\frac{V_1}{V_2}=\frac{N_1}{N_2}=\frac{200}{100}=2
\]

The secondary has half as many turns as the primary in the ideal transformer model. Real transformers have losses and voltage regulation, so measured values will not be perfectly ideal.

## 2. Transformer diagnosis

| Observation | Concept to check |
|---|---|
| Secondary voltage is lower under load | Winding resistance, leakage reactance and voltage regulation |
| Transformer becomes warm | Copper and core losses |
| No-load current is not zero | Magnetising current and core-loss component |
| Frequency is changed | Core flux may change; the voltage-to-frequency ratio matters |

For sinusoidal operation, the RMS emf equation is:

\[
E=4.44fN\Phi_m
\]

where \(f\) is frequency, \(N\) is turns and \(\Phi_m\) is maximum core flux in webers.

## 3. Induction motor: speed and slip

A three-phase induction motor has four poles and operates from a 50 Hz supply. Its rotor speed is 1440 rpm.

Synchronous speed:

\[
N_s=\frac{120f}{P}
=\frac{120(50)}{4}=1500\text{ rpm}
\]

Slip:

\[
s=\frac{N_s-N_r}{N_s}
=\frac{1500-1440}{1500}=0.04=4\%
\]

Rotor frequency:

\[
f_r=sf=0.04(50)=2\text{ Hz}
\]

The rotor runs below synchronous speed in motoring operation because relative motion between the rotating magnetic field and rotor is needed to induce rotor current and produce torque.

## 4. What if the rotor speed were synchronous?

At \(N_r=N_s\), slip would be zero. In the ideal induction-motor explanation, there would be no relative motion, no induced rotor emf, and no electromagnetic torque. Hence an induction motor cannot produce motoring torque at exact synchronous speed.

## 5. Common errors

- Using the number of pole pairs where the formula expects total poles.
- Reporting slip as 60 instead of 4% (or 0.04).
- Assuming rotor frequency is always the supply frequency.
- Treating kVA as kW without knowing power factor.

## 6. Practice

A six-pole induction motor is supplied at 50 Hz and runs at 960 rpm. Find synchronous speed, slip and rotor frequency.

\[
N_s=\frac{120(50)}{6}=1000\text{ rpm}
\]

\[
s=\frac{1000-960}{1000}=0.04=4\%
\]

\[
f_r=0.04(50)=2\text{ Hz}
\]

**Answer:** 1000 rpm, 4%, 2 Hz.

**Exam takeaway:** Keep transformer kVA/current calculations separate from induction-motor speed/slip calculations; state all assumptions clearly.