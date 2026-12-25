# Lesson 98 — Integrated Practice Set 8 — Full-Syllabus Mixed Challenge

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. DC and AC distinction

**Question:** A resistor of 10 Ω is connected to 20 V DC. Find current and power. If instead 20 V RMS AC is applied to the ideal resistor, what are average power and RMS current?

**Solution:** DC: I=20/10=2 A, P=VI=40 W. AC: Irms=20/10=2 A and average real power=Vrms²/R=400/10=40 W.

### 2. Three-phase and energy

**Question:** A balanced three-phase load takes 5 A from a 400 V supply at 0.75 pf for 4 hours. Find real power and energy.

**Solution:** P=√3×400×5×0.75≈2.598 kW. Energy=2.598×4≈10.392 kWh.

### 3. Transformer and load

**Question:** An ideal transformer steps 230 V down to 23 V. A 4.6 Ω resistive load is connected. Find load current and primary current.

**Solution:** Turns/voltage ratio=0.1. Secondary current=23/4.6=5 A. Ideal primary current=I2×V2/V1=5×0.1=0.5 A.

### 4. Motor slip

**Question:** A 6-pole induction motor on 60 Hz supply runs at 1,160 rpm. Find synchronous speed, slip and rotor frequency.

**Solution:** Ns=120×60/6=1200 rpm. s=(1200−1160)/1200=0.03333=3.333%. fr=sf=2 Hz.

### 5. Rectifier

**Question:** An ideal full-wave rectifier has peak input 28 V and a 140 Ω load. Find average output and average load current.

**Solution:** VDC=2×28/π=17.83 V. IDC=17.83/140=0.1274 A=127.4 mA.

### 6. BJT

**Question:** A transistor has β=80 and base current 25 μA in active mode. Find collector current.

**Solution:** IC=βIB=80×25 μA=2 mA.

### 7. Op-amp

**Question:** An inverting amplifier has gain −8 and input +0.15 V. Find ideal output.

**Solution:** Vo=−8×0.15=−1.2 V, provided the output swing permits linear operation.

### 8. Digital logic

**Question:** Simplify F=AB+AB'+A'B.

**Solution:** AB+AB'=A(B+B')=A. Then A+A'B=A+B by absorption/distributive identity. Therefore F=A+B.

### 9. Cross-topic reasoning

**Question:** Why should all numerical answers include units and assumptions?

**Solution:** Units expose conversion errors, while assumptions identify the model used (ideal/practical components, balanced phases, RMS/peak values, active transistor region, and so on). They make the solution reproducible and physically interpretable.

### 10. Exam method

**Question:** Give a reliable sequence for solving an unfamiliar circuit numerical.

**Solution:** Draw or annotate the circuit; list knowns and unknowns; identify the model and assumptions; choose governing laws; solve symbolically where practical; substitute with units; check signs, units, limiting behaviour and physical plausibility.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
