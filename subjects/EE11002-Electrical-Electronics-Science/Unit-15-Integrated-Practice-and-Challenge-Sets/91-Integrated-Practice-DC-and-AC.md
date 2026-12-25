# Lesson 91 — Integrated Practice Set 1 — DC Networks and AC Fundamentals

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. DC network reduction

**Question:** A 24 V ideal source feeds a 4 Ω resistor in series with 12 Ω and 6 Ω in parallel. Find total current and power in the 6 Ω resistor.

**Solution:** Parallel equivalent = (12×6)/(12+6)=4 Ω. Total resistance=4+4=8 Ω. Source current=24/8=3 A. Parallel voltage=3×4=12 V. Current through 6 Ω=12/6=2 A. Power in 6 Ω=I²R=2²×6=24 W.

### 2. KCL node equation

**Question:** A node is connected to a 12 V node through 2 kΩ, to ground through 4 kΩ, and receives 1 mA from an independent current source. Find node voltage V.

**Solution:** Take currents leaving the node through resistors and the source injection as positive into node: (V−12)/2k + V/4k = 1mA. Multiply by 4k: 2(V−12)+V=4. Thus 3V=28 and V=9.333 V.

### 3. Thevenin equivalent

**Question:** A 15 V source with a 5 Ω series resistor feeds an output terminal; a 10 Ω resistor is connected from output to ground. Find Vth and Rth at the output terminals (load is external).

**Solution:** Open-circuit output voltage is the divider voltage across 10 Ω: Vth=15×10/(5+10)=10 V. Deactivate the ideal source (short it): Rth=5||10=50/15=3.333 Ω.

### 4. Sinusoidal conversion

**Question:** A sinusoidal voltage has peak value 170 V and frequency 50 Hz. Find RMS value, angular frequency and period.

**Solution:** Vrms=170/√2=120.21 V. ω=2πf=314.16 rad/s. T=1/f=0.02 s=20 ms.

### 5. Series RL

**Question:** A 100 V RMS source supplies R=6 Ω and XL=8 Ω in series. Find current, power factor and real power.

**Solution:** |Z|=√(6²+8²)=10 Ω. I=100/10=10 A. pf=R/|Z|=0.6 lagging. P=I²R=600 W.

### 6. Series RLC

**Question:** A series circuit has R=30 Ω, XL=50 Ω and XC=10 Ω across 200 V RMS. Find current and power factor.

**Solution:** Net reactance=40 Ω inductive. |Z|=√(30²+40²)=50 Ω. I=200/50=4 A. pf=30/50=0.6 lagging.

### 7. Power triangle

**Question:** A load takes 2 kW at 0.8 lagging power factor. Find apparent and reactive power.

**Solution:** S=P/pf=2/0.8=2.5 kVA. sinφ=√(1−0.8²)=0.6. Q=S sinφ=2.5×0.6=1.5 kvar inductive.

### 8. Frequency effect

**Question:** An ideal inductor of 0.1 H is connected to a 50 Hz supply. Find its reactance. What is its reactance at 100 Hz?

**Solution:** At 50 Hz, XL=2π×50×0.1=31.42 Ω. At 100 Hz, XL=62.83 Ω; doubling frequency doubles inductive reactance.

### 9. Maximum power transfer

**Question:** A network has Vth=20 V and Rth=5 Ω. Find the load for maximum power and the maximum power.

**Solution:** RL=Rth=5 Ω. Pmax=Vth²/(4Rth)=400/20=20 W.

### 10. Concept synthesis

**Question:** Why can superposition be used to find branch current but not directly branch power?

**Solution:** Linear circuit responses add algebraically, so voltage/current contributions can be superposed. Power is nonlinear (for example P=I²R); calculate total voltage/current first, then calculate power.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
