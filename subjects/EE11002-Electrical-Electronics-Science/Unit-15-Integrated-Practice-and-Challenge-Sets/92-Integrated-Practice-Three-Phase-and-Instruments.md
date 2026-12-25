# Lesson 92 — Integrated Practice Set 2 — Three-Phase and Instrumentation

**Subject:** EE11002 — Electrical and Electronics Science  
**Level:** Integrated numerical and conceptual practice. Each problem is followed by a worked solution; attempt it independently before reading the answer.

## Problems and worked solutions

### 1. Star load

**Question:** A balanced star load has phase resistance 20 Ω and is supplied by 415 V line voltage. Find phase voltage, line current and total power.

**Solution:** Vph=415/√3=239.60 V. IL=Iph=239.60/20=11.98 A. Unity-pf total power=√3×415×11.98≈8.61 kW.

### 2. Delta load

**Question:** A balanced delta load has 40 Ω impedance per phase and is supplied at 400 V line voltage. Find phase current and line current.

**Solution:** Vph=VL=400 V. Iph=400/40=10 A. IL=√3×10=17.32 A.

### 3. Three-phase real power

**Question:** A balanced load takes 15 A from a 415 V three-phase supply at 0.8 lagging power factor. Find real power.

**Solution:** P=√3×415×15×0.8≈8.63 kW.

### 4. Reactive and apparent power

**Question:** A balanced three-phase load takes 10 A at 400 V and 0.6 lagging power factor. Find S, P and Q.

**Solution:** S=√3×400×10=6.928 kVA. P=S×0.6=4.157 kW. sinφ=0.8, so Q=5.543 kvar.

### 5. Energy meter

**Question:** A 2 kW load operates for 3.5 hours. Find energy consumed and cost at ₹6.50 per kWh.

**Solution:** E=2×3.5=7 kWh. Cost=7×6.50=₹45.50.

### 6. Ammeter shunt

**Question:** An ammeter movement has resistance 0.1 Ω and full-scale current 1 mA. A shunt is required to extend the range to 1 A. Find shunt resistance.

**Solution:** Voltage across movement at full scale=0.001×0.1=0.0001 V. Shunt current=1−0.001=0.999 A. Rsh=0.0001/0.999≈0.0001001 Ω.

### 7. Voltmeter multiplier

**Question:** A meter movement has resistance 100 Ω and full-scale current 1 mA. Find the series resistance required for a 10 V voltmeter.

**Solution:** Total resistance required=V/I=10/0.001=10,000 Ω. Series multiplier=10,000−100=9,900 Ω.

### 8. Instrument connection

**Question:** Explain the result of connecting an ammeter in parallel with a supply.

**Solution:** An ammeter has very low resistance; direct parallel connection can produce a very large current and damage equipment or create a hazard. It must be connected in series with the measured branch.

### 9. Balanced-system check

**Question:** In a star-connected balanced load, line current is 8 A and line voltage is 400 V. Find phase current and phase voltage.

**Solution:** Iph=IL=8 A. Vph=VL/√3=400/√3=230.94 V.

### 10. Measurement interpretation

**Question:** A wattmeter reads 1.8 kW while a load operates for 2 hours. What energy is recorded?

**Solution:** Energy=P×t=1.8×2=3.6 kWh.

## Final checking checklist

- [ ] Did I identify the correct circuit/device model?
- [ ] Did I distinguish line and phase values, peak and RMS values, and input and output quantities?
- [ ] Did I keep units consistent throughout?
- [ ] Did I check region assumptions and practical output/current limits?
- [ ] Can I explain why the method works, not merely reproduce the calculation?
