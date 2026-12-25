# Lesson 54 — Electrical Machines: Advanced Exam Practice

**Level:** Challenging · **Focus:** DC machine, transformer, induction motor

## 1. Formula map

DC machine generated/back EMF:

\[
E=\frac{P\Phi ZN}{60A}
\]

Transformer (sinusoidal flux):

\[
E=4.44fN\Phi_m
\]

Induction motor:

\[
N_s=\frac{120f}{P},\qquad s=\frac{N_s-N_r}{N_s},\qquad f_r=sf
\]

## 2. Worked problem A — DC generator EMF (5 marks)

A 4-pole wave-wound generator has \(Z=600\) conductors, flux per pole \(0.02\) Wb, and speed \(1000\) rpm. Wave winding has \(A=2\) parallel paths.

\[
E=\frac{4(0.02)(600)(1000)}{60(2)}=400\text{ V}
\]

**Trap:** For a simplex lap winding, \(A=P\); for a simplex wave winding, \(A=2\).

## 3. Worked problem B — Transformer turns and current (5 marks)

An ideal transformer has \(N_1=1000\), \(N_2=200\), and primary voltage \(V_1=230\) V.

\[
\frac{V_2}{V_1}=\frac{N_2}{N_1}=\frac15
\Rightarrow V_2=46\text{ V}
\]

If the secondary supplies \(2\) A, ideal input current is:

\[
V_1I_1=V_2I_2\Rightarrow I_1=\frac{46(2)}{230}=0.4\text{ A}
\]

Current ratio is inverse of turns ratio.

## 4. Worked problem C — Transformer efficiency (5 marks)

A transformer delivers \(8\) kW. Iron loss is \(150\) W and copper loss at this operating load is \(250\) W.

\[
P_{in}=8000+150+250=8400\text{ W}
\]

\[
\eta=\frac{P_{out}}{P_{in}}\times100
=\frac{8000}{8400}\times100=95.24\%
\]

Do not add losses to output when calculating efficiency's denominator without first identifying output power; here total input is output plus losses.

## 5. Worked problem D — Induction motor slip (5 marks)

A 4-pole, 50 Hz induction motor runs at \(1440\) rpm.

\[
N_s=\frac{120(50)}{4}=1500\text{ rpm}
\]

\[
s=\frac{1500-1440}{1500}=0.04=4\%
\]

\[
f_r=sf=0.04(50)=2\text{ Hz}
\]

## 6. Exam practice

**Q1 (2 marks).** Find synchronous speed of a 6-pole, 50 Hz motor.  
**Answer:** \(N_s=120(50)/6=1000\) rpm.

**Q2 (5 marks).** A transformer has 500 primary turns and 100 secondary turns. If primary voltage is 220 V, find ideal secondary voltage.  
**Answer:** \(44\) V.

**Q3 (5 marks).** Explain why an induction motor rotor cannot reach synchronous speed while producing torque.  
**Answer:** At synchronous speed, relative speed between rotating field and rotor is zero; induced rotor EMF/current and electromagnetic torque vanish in the ideal steady-state model.

## Common traps

- Using line frequency as rotor frequency without multiplying by slip.
- Reversing transformer current and voltage ratios.
- Forgetting winding parallel paths in the DC EMF equation.
