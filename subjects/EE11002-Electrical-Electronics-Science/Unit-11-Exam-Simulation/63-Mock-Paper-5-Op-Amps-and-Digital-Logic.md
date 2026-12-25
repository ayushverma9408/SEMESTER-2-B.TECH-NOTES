# Lesson 63 — Mock Paper 5 — Op-Amps and Digital Logic

**Subject:** EE11002 — Electrical and Electronics Science  
**Coverage:** Linear op-amp circuits, Boolean algebra, K-maps and multiplexers  
**Suggested time:** 60 minutes · **Total:** 25 marks

## Instructions

- Attempt the paper closed-book before reading the solutions.
- Show formula, substitution, units and final answer for numerical questions.
- Assume ideal devices only where explicitly stated.
- Suggested marking: Q1 = 2, Q2 = 5, Q3 = 8, Q4 = 10.

## Question paper

### Q1 (2 marks)

Find the gain of an inverting amplifier with Rf=47 kΩ and Rin=10 kΩ.

### Q2 (5 marks)

Simplify F=AB+AB'+A'B.

### Q3 (8 marks)

An ideal non-inverting amplifier has Rf=90 kΩ and Rg=10 kΩ. Find gain and output for Vin=0.25 V. State the practical limitation.

### Q4 (10 marks)

Implement F(A,B,C)=Σm(0,2,5,7) using a 4:1 MUX with A and B as select lines. Give I0 to I3 as functions of C.

## Worked answer key

### Q1 (2 marks) — Solution

Av=−Rf/Rin=−4.7.

### Q2 (5 marks) — Solution

AB+AB'=A. Thus F=A+A'B=A+B.

### Q3 (8 marks) — Solution

Av=1+Rf/Rg=10. Vout=2.5 V, provided the output does not exceed supply-rail and operating limits.

### Q4 (10 marks) — Solution

AB=00: m0=1,m1=0 so I0=C'. AB=01: m2=1,m3=0 so I1=C'. AB=10: m4=0,m5=1 so I2=C. AB=11: m6=0,m7=1 so I3=C. Therefore I0=C', I1=C', I2=C, I3=C.

## Self-evaluation checklist

- [ ] I attempted all four questions before checking the key.
- [ ] I wrote units and sign/direction wherever relevant.
- [ ] I checked assumptions such as ideal operation, balanced load and device region.
- [ ] I can explain the method without memorising only the final answer.

**Review rule:** Rework every incorrect question after a short gap, without looking at the solution. Record whether the error was conceptual, formula selection, algebra, arithmetic or units.
