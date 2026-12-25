# Lesson 62 — Mock Paper 4 — BJT and MOSFET Analysis

**Subject:** EE11002 — Electrical and Electronics Science  
**Coverage:** BJT bias, operating-region checks and enhancement MOSFET  
**Suggested time:** 60 minutes · **Total:** 25 marks

## Instructions

- Attempt the paper closed-book before reading the solutions.
- Show formula, substitution, units and final answer for numerical questions.
- Assume ideal devices only where explicitly stated.
- Suggested marking: Q1 = 2, Q2 = 5, Q3 = 8, Q4 = 10.

## Question paper

### Q1 (2 marks)

A BJT has β=120 and base current 20 μA. Estimate collector current in active mode.

### Q2 (5 marks)

An enhancement NMOS has Vth=2 V, VGS=6 V and VDS=1 V. Identify its region.

### Q3 (8 marks)

A grounded-emitter NPN circuit has VCC=10 V, RB=390 kΩ, RC=2 kΩ, β=80 and VBE=0.7 V. Estimate IB, IC and VCE, then check the active-mode assumption.

### Q4 (10 marks)

For a long-channel enhancement NMOS, Vth=1.5 V, VGS=5.5 V, VDS=5 V and kn=0.4 mA/V² using ID=(1/2)kn(VGS−Vth)² in saturation. Check region and calculate ID.

## Worked answer key

### Q1 (2 marks) — Solution

IC≈βIB=120×20 μA=2.4 mA, subject to active-region operation.

### Q2 (5 marks) — Solution

VOV=VGS−Vth=4 V. Since 0≤VDS<VOV, it is in the triode region.

### Q3 (8 marks) — Solution

IB=(10−0.7)/390 kΩ=23.85 μA. IC≈80×23.85 μA=1.908 mA. VCE=10−(1.908 mA)(2 kΩ)=6.184 V. This is well above saturation voltage, so the active estimate is consistent.

### Q4 (10 marks) — Solution

VOV=5.5−1.5=4 V. Since VDS=5 V≥4 V, saturation condition is met. ID=0.5×0.4×4²=3.2 mA. This answer uses the explicitly stated kn convention.

## Self-evaluation checklist

- [ ] I attempted all four questions before checking the key.
- [ ] I wrote units and sign/direction wherever relevant.
- [ ] I checked assumptions such as ideal operation, balanced load and device region.
- [ ] I can explain the method without memorising only the final answer.

**Review rule:** Rework every incorrect question after a short gap, without looking at the solution. Record whether the error was conceptual, formula selection, algebra, arithmetic or units.
